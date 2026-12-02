# M2 pricing: architecture and implementation

This is how fee quotes work inside SwiftDrop, and which files implement them. The cluster, Helm, ConfigMaps, and Secrets that run this service are in [09-deployment-architecture.md](09-deployment-architecture.md).

Related documents already in the repository:

| Document | What it covers |
|---|---|
| [04-m2-pricing-zones-issue-15.md](04-m2-pricing-zones-issue-15.md) | Issue checklist and the decisions that were signed off |
| [05-m2-design-notes.md](05-m2-design-notes.md) | Patterns. Written when the chain was base, weight, size, express, and COD. The chain in code is now the longer one in section 5. |
| [diagrams/m2-pricing-zones](diagrams/m2-pricing-zones/) | ER diagram, fee sequence, and class diagram |
| [contracts/openapi/pricing-service.v1.yaml](../contracts/openapi/pricing-service.v1.yaml) | The HTTP contract |
| [infra/helm/README.md](../infra/helm/README.md) | How the pricing chart is installed |

Owner: M2, S.J. Wijewardana (sasindu345). The service is `services/pricing-service`. The public page is `apps/web` route `/quote`. Admin screens are under `/admin/pricing`.

## 1. Where pricing sits

Pricing answers one question: what does this parcel cost, right now, for this lane. It does not create a parcel, assign a courier, or publish a Kafka event. Parcel booking belongs to M3. After a customer accepts a quote, `parcel-service` calls `GET /api/v1/pricing/quotes/{quoteId}` and checks that the stored fee still matches.

```mermaid
flowchart LR
  Browser --> Web["web /quote"]
  Web --> Ingress
  Ingress --> GW[api-gateway]
  GW --> PR[pricing-service]
  PR --> PG[(Postgres pricing_db)]
  PR --> RD[(Redis quote snapshot)]
  PA[parcel-service] -->|lookup by quote id| GW
```

A quote is issued once and stored. A later lookup returns that snapshot. An admin rate change applies to new quotes only. The customer who was shown LKR 609.50 still pays LKR 609.50 until the quote expires.

Two replicas run in Kubernetes because the snapshot is in Redis. The pod that answers the lookup does not have to be the pod that calculated the fee.

## 2. Request path

1. The browser opens `/quote` on the web host (`swiftdrop.local` on kind, `swiftdrop.sapunipathirana.me` on the live cluster).
2. The Next.js page loads districts through the gateway. It does not embed the zone list in the component.
3. `services/api-gateway/src/main/resources/application.yml` routes `/api/v1/pricing/**` and `/api/v1/admin/pricing/**` to `pricing-service` on port 8083.
4. The gateway allows these paths without a token: `POST /api/v1/pricing/quotes`, `GET /api/v1/pricing/zones`, `/special-handling`, `/locate`, and `/address-search`.
5. `GET /api/v1/pricing/quotes/{quoteId}` requires a bearer token. Every `/api/v1/admin/pricing/**` path requires the ADMIN role.
6. The service enforces the same public list itself, in `application.yml` under `swiftdrop.security.public-paths`. The gateway is not the only check.
7. On book, the web wizard at `apps/web/src/app/customer/book/book-delivery-wizard.tsx` reloads the quote. If it is still valid and the request has not changed, it reuses `quoteId`. Otherwise it issues a new quote. `parcel-service` then validates that id.

A merchant token on the public quote path is optional. `QuoteController` reads `merchantId` from the token when one is present and applies that merchant's agreement. A visitor with no token is priced at the counter rate. A malformed merchant claim does not fail the quote.

## 3. Inside the service

The code is hexagonal. Dependencies point inward. `domain` has no Spring, JPA, or Hibernate types. `LayeredArchitectureTest` checks that with ArchUnit on every unit-test run.

| Layer | Package | Responsibility |
|---|---|---|
| HTTP | `lk.swiftdrop.pricing.api` | Controllers, request and response records, `QuoteApiMapper`. Bean Validation on the way in. problem+json on the way out. |
| Application | `lk.swiftdrop.pricing.application` | Use cases: issue a quote, look one up, administer rates. Outbound ports are interfaces in `application/port/out`. |
| Domain | `lk.swiftdrop.pricing.domain` | Zones, rate cards, money, and the fee rules in `domain/policy`. |
| Infrastructure | `lk.swiftdrop.pricing.infrastructure` | JPA adapters, `RedisQuoteStore`, district GeoJSON, Nominatim client, Micrometer meters. |

`spring.jpa.hibernate.ddl-auto` is `validate`. Flyway owns the schema. Hibernate only checks that the entities match it.

Configuration is environment variables only. `application.yml` reads `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `REDIS_HOST`, `REDIS_PASSWORD`, `KEYCLOAK_ISSUER`, `KEYCLOAK_JWKS_URI`, `PRICING_QUOTE_TTL`, `PRICING_QUOTE_ZONE_ID`, `OSRM_URL`, and `GEOCODER_URL`. In Kubernetes those come from the pricing ConfigMap and from `swiftdrop-app-secrets`. Locally they come from the repository `.env`. No secret is written into `application.yml`.

Jackson ignores unknown properties on quote JSON. A quote can be written by one replica and read, minutes later, by a replica running a newer or older build during a rolling update.

## 4. Data

Migrations live in `services/pricing-service/src/main/resources/db/migration/`. Fees and district names are SQL, not Java constants and not React constants.

| Migration | What it creates |
|---|---|
| `V1__baseline.sql` | Starting schema. |
| `V2__create_zones.sql` | `zone` and `district_zone`. |
| `V3__create_size_class.sql` | Size classes and their multipliers. |
| `V4__create_rate_card.sql` | Rate cards with `effective_from` and `effective_to`. |
| `V5__seed_zones_and_districts.sql` | Nine provinces and all 25 districts. |
| `V6__seed_size_classes_and_rate_cards.sql` | Four size classes and 81 rate-card pairs. The price of a lane follows the shortest path across province borders, so Colombo to Kandy is cheaper than Colombo to Jaffna. |
| `V7__add_size_class_dimensions.sql` | Maximum dimensions per size class. |
| `V8__create_volumetric_divisor.sql` | Volumetric weight. |
| `V9__create_rate_card_weight_tier.sql` | Weight tiers on a rate card. |
| `V10__create_remote_area_surcharge.sql` | Extra charge for a remote district. |
| `V11__create_insurance_band.sql` | Insurance bands on declared value. |
| `V12__create_merchant_agreement.sql` | Negotiated merchant terms. |
| `V13__create_distance_reference_data.sql` | Reference distances used when OSRM is absent. |
| `V14__create_distance_rate.sql` | Distance-based charge. |
| `V15__fix_geography.sql` | Restores the canonical district mapping and adds triggers. `INSERT`, `UPDATE`, and `DELETE` on `district_zone` are rejected, and a zone's code, name, and active flag cannot change. A later migration that must edit geography runs `SET LOCAL swiftdrop.allow_geography_change = 'on'` first. |
| `V16__create_pricing_extensions.sql` | `pricing_setting` (fuel, tax, minimum), `distance_band`, `special_handling`, `same_day_vehicle`. Seed values are the starting configuration. |
| `V17__pricing_settings_admin.sql` | Marks those tables as admin-maintained and adds `same_day_cutoff`. |

### Zones

Geography is fixed master data. The admin UI can read it. It cannot move a district to another province.

| Code | Province | Districts |
|---|---|---|
| `WP` | Western | Colombo, Gampaha, Kalutara |
| `CP` | Central | Kandy, Matale, Nuwara Eliya |
| `SP` | Southern | Galle, Matara, Hambantota |
| `NP` | Northern | Jaffna, Kilinochchi, Mannar, Mullaitivu, Vavuniya |
| `EP` | Eastern | Ampara, Batticaloa, Trincomalee |
| `NWP` | North Western | Kurunegala, Puttalam |
| `NCP` | North Central | Anuradhapura, Polonnaruwa |
| `UP` | Uva | Badulla, Monaragala |
| `SGP` | Sabaragamuwa | Kegalle, Ratnapura |

### Rate cards

Money is LKR, `BigDecimal`, scale 2, `HALF_UP` on every breakdown line, then the lines are summed. The lines therefore add up to the total.

A card applies when `effective_from` is on or before the quote date and `effective_to` is null or after that date. If two cards match, the newest `effective_from` wins. An exact tie is an error, not a silent pick. An admin price change sets `effective_to` on the current row and inserts a new row. Rows are not deleted. Periods are half-open, so a card that starts the day another ends leaves no gap and no overlap. A real overlap is `409 RATE_CARD_OVERLAP`.

## 5. Fee pipeline

`domain/policy/FeeCalculator.java` builds the chain in `defaultPipeline()`. The formula is the shape of the object graph. Adding a rule means adding a decorator. `FeeCalculator` itself does not contain the arithmetic.

From the inside out, as the class documents it:

```text
TAX(
  COD(
    INSURANCE(
      MERCHANT_DISCOUNT(
        REMOTE_AREA(
          SPECIAL_HANDLING(
            FUEL(
              MINIMUM_CHARGE(
                EXPRESS(
                  SIZE(
                    LaneCharge + LineHaul + Weight
                  ))))))))))
```

| Step | Class | What it charges |
|---|---|---|
| Lane | `LaneChargeStrategy` | The rate card for the two zones. `ZoneMatrixStrategy` is the earlier lane strategy and remains in the package. |
| Line haul | `LineHaulStrategy` | The distance band. Same-day does not pay line haul. |
| Weight | `TieredWeightStrategy` | Chargeable weight. `ChargeableWeightPolicy` chooses actual weight or volumetric weight. |
| Size | `SizeSurchargeDecorator` | `(size multiplier - 1)` on the rounded total underneath. |
| Express | `ExpressSurchargeDecorator` | Express multiplier on the rounded total underneath. |
| Minimum | `MinimumChargeDecorator` | Floors the transport charge. |
| Fuel | `FuelSurchargeDecorator` | Fuel percent from `pricing_setting`. |
| Handling | `SpecialHandlingDecorator` | Fragile, perishable, liquid, signature. Each option has its own amount. |
| Remote area | `RemoteAreaSurchargeDecorator` | Extra amount when a district is remote. |
| Merchant discount | `MerchantDiscountDecorator` | The caller's agreement, when a merchant token was present. |
| Insurance | `InsuranceSurchargeDecorator` | A fraction of declared value, not of the shipping total. |
| COD | `CodFeeDecorator` | A fraction of the cash being collected, not of the shipping total. |
| Tax | `TaxDecorator` | Tax percent on the finished total. |

A rule that has no configuration adds nothing, so a context without the later settings still prices. `CompositePricingStrategy` runs lane, line haul, and weight as one strategy, which is what the decorators wrap. `PricingDecorator` is the base for a layer that charges against the rounded total beneath it.

`FeeCalculator.calculate` rejects a non-positive weight before any rule runs. Each rule then only describes its own line. `FeeBreakdown` is immutable. `plus` returns a new breakdown.

`PricingPolicyConfiguration` publishes the calculator as a Spring bean. Tests can pass a different pipeline to the second constructor.

### Distance and same-day

Every lane is measured, because line haul needs a distance. Only same-day lanes update the same-day distance meter. When `OSRM_URL` is set, pricing asks OSRM with a short timeout (`OSRM_CONNECT_TIMEOUT`, `OSRM_READ_TIMEOUT`) and caches the result. When the URL is blank, or OSRM fails, the distance is estimated and labelled `ESTIMATED`. The quote does not wait for a router that is down. A circuit breaker stays open for `OSRM_BREAKER_OPEN_FOR` (default 30 seconds).

Same-day distance is scaled by the vehicle (`same_day_vehicle`). From `pricing_setting.same_day_cutoff`, in `Asia/Colombo`, a `SAME_DAY` quote is refused with `422 SAME_DAY_CUTOFF_PASSED` before the lane is measured. Standard and express are unaffected. A null cut-off means same-day is allowed all day.

### Map and address search

`infrastructure/geo/GeoJsonDistrictLocator.java` uses district boundaries shipped in `src/main/resources/geo/` (geoBoundaries ADM2, licence in `NOTICE.md`). `GET /api/v1/pricing/locate` maps a point to a district. A quote point outside its named district is `LOCATION_DISTRICT_MISMATCH` or `OUTSIDE_COVERAGE`.

`GET /api/v1/pricing/address-search` calls a Nominatim-compatible geocoder (`GEOCODER_URL`, country `lk`). Results outside coverage are dropped. If `GEOCODER_URL` is blank the endpoint returns `503 ADDRESS_SEARCH_UNAVAILABLE`, so a typed address never leaves the service until an operator chooses a geocoder. Calls are at least one second apart, cached in Redis under a hash of the query, and behind a circuit breaker. The web search box is shown only when `ADDRESS_SEARCH_ENABLED=true`.

## 6. Quote lifecycle

| Step | Class | What happens |
|---|---|---|
| Validate and price | `application/query/QuotePricingService.java` | Resolves districts to zones, selects the rate card, builds a `PricingContext`, runs `FeeCalculator`. |
| Issue | `application/command/QuoteIssuanceService.java` | Stores the result and returns the id, fee, breakdown, and expiry. |
| Store | `infrastructure/redis/RedisQuoteStore.java` | Key `pricing:quote:<id>`. TTL is `PRICING_QUOTE_TTL`, default `PT15M`. |
| Lookup | `application/query/QuoteLookupService.java` | Returns the stored `QuoteSnapshot`. Unknown and expired both become `404 QUOTE_NOT_FOUND`, so expiry is not distinguishable from a guess. Request fields are never copied into the response. |

The snapshot includes the fee, the breakdown lines, zones, districts, weight, size class, service level, COD amount, issue time, and expiry time. Later extensions also carry `estimatedTransitDays`, `vehicleType`, `specialHandling`, and a 12-character `pricingVersion` fingerprint of the tariff that was used.

`QuoteController` maps HTTP to these two use cases:

- `POST /api/v1/pricing/quotes` is public.
- `GET /api/v1/pricing/quotes/{quoteId}` requires a bearer token.

## 7. HTTP API

Contract: `contracts/openapi/pricing-service.v1.yaml`.

### Public

| Method and path | Controller | Who |
|---|---|---|
| `POST /api/v1/pricing/quotes` | `api/v1/QuoteController.java` | Anyone. A merchant token applies negotiated rates. |
| `GET /api/v1/pricing/quotes/{quoteId}` | `QuoteController` | Any authenticated caller. Used by the booking flow and by parcel-service. |
| `GET /api/v1/pricing/zones` | `api/v1/ZoneController.java` | Anyone. The nine provinces. |
| `GET /api/v1/pricing/special-handling` | `api/v1/CoverageController.java` | Anyone. Options for the form. |
| `GET /api/v1/pricing/locate` | `CoverageController` | Anyone. Point to district. |
| `GET /api/v1/pricing/address-search` | `api/v1/AddressSearchController.java` | Anyone. `503` when no geocoder is configured. |
| `GET /api/v1/pricing/meta/whoami` | `api/v1/MetaController.java` | Caller identity for debugging the token. |

### Admin

All of these require role ADMIN. Geography writes were removed in phase 6. Zones and districts are read-only.

| Method and path | Controller | What an admin does |
|---|---|---|
| `GET /api/v1/admin/pricing/zones` | `admin/AdminZoneController.java` | List provinces. |
| `GET /api/v1/admin/pricing/districts` | `AdminZoneController` | List the fixed district mapping. |
| `GET/POST /api/v1/admin/pricing/rate-cards` | `admin/AdminRateCardController.java` | List and publish a new card. |
| `GET /api/v1/admin/pricing/rate-cards/{id}` | `AdminRateCardController` | One card. |
| `PUT /api/v1/admin/pricing/rate-cards/{id}/closure` | `AdminRateCardController` | Close the card in force. |
| `GET/PUT /api/v1/admin/pricing/size-classes` and `/{code}` | `admin/AdminSizeClassController.java` | Read and update size classes. |
| `GET/POST /api/v1/admin/pricing/settings` | `admin/AdminPricingConfigurationController.java` | Fuel, tax, minimum, cut-off. Published from a date that is today or later. |
| `GET/POST /api/v1/admin/pricing/distance-bands` | `AdminPricingConfigurationController` | A band set must start at 0 km, chain without gaps, and end open. |
| `GET/POST /api/v1/admin/pricing/special-handling` | `AdminPricingConfigurationController` | Add an option. `409` if the code exists. |
| `PUT /api/v1/admin/pricing/special-handling/{code}` | `AdminPricingConfigurationController` | Edit or retire an option. |
| `GET /api/v1/admin/pricing/vehicles` | `AdminPricingConfigurationController` | Same-day vehicles. |
| `PUT /api/v1/admin/pricing/vehicles/{code}` | `AdminPricingConfigurationController` | Edit limits or switch a vehicle off. Weight cannot exceed the 100 kg a quote accepts. |
| `GET/PUT /api/v1/admin/pricing/remote-areas` | `admin/AdminRemoteAreaController.java` | Remote surcharge per district. |
| `GET/PUT /api/v1/admin/pricing/merchants/.../agreements` | `admin/AdminMerchantAgreementController.java` | Merchant discount agreements. |

Settings and distance bands are versioned. A date in the past is `422 EFFECTIVE_DATE_IN_PAST`. A period that collides with one already published is `409`.

## 8. Web

| Screen | Files |
|---|---|
| Public quote | `apps/web/src/components/pricing-form.tsx`, `apps/web/src/lib/pricing.ts`, `apps/web/src/lib/pricing-api.ts` |
| Admin home | `apps/web/src/app/admin/pricing/page.tsx` |
| Zones, read-only | `apps/web/src/app/admin/pricing/zones/page.tsx` |
| Rate cards | `apps/web/src/app/admin/pricing/rate-cards/page.tsx` |
| Fees, bands, handling, vehicles | `apps/web/src/app/admin/pricing/settings/page.tsx` |
| Remote areas | `apps/web/src/app/admin/pricing/remote-areas/page.tsx` |
| Merchant agreements | `apps/web/src/app/admin/pricing/merchants/page.tsx` |
| Server actions | `apps/web/src/lib/pricing-actions.ts` and `pricing-settings-actions` tests beside them |

`pricing.ts` holds the pure helpers the coverage gate measures: `validateQuoteForm`, `visibleBreakdown`, `breakdownLabel`, `quoteToBookingHref`, `quoteFromSearchParams`, `canReuseQuote`. The widget calls `onQuote` and navigates to `/customer/book` with the districts, addresses, map coordinates, dimensions, service level, vehicle, COD, declared value, handling options, and `quoteId`.

The map is a Leaflet component mounted only when the user opens it, and only when `MAP_TILE_URL` is set. Dev Helm sets OpenStreetMap tiles. Production leaves the tile URL blank until a tile service licensed for production is chosen. Colours use the web app's CSS variables.

## 9. How it is configured in the cluster

From `infra/helm/charts/pricing-service/values.yaml`, rendered into the pricing ConfigMap:

| Variable | Value | Read by |
|---|---|---|
| `DB_NAME` | `pricing_db` | `spring.datasource.url` |
| `DB_USER` | `pricing_svc` | `spring.datasource.username` |
| `PRICING_QUOTE_TTL` | `PT15M` | `swiftdrop.pricing.quote-ttl` |
| `PRICING_QUOTE_ZONE_ID` | `Asia/Colombo` | Same-day cut-off clock |
| `OSRM_URL` | empty unless an overlay sets it | `swiftdrop.pricing.routing.url` |

From the umbrella `global.commonConfig`, also in that ConfigMap: `DB_HOST=postgres`, `DB_PORT=5432`, `REDIS_HOST=redis`, `REDIS_PORT=6379`, `KEYCLOAK_ISSUER`, `KEYCLOAK_JWKS_URI`.

From Secret `swiftdrop-app-secrets`: `DB_PASSWORD`, `REDIS_PASSWORD`.

The live overlay adds `MANAGEMENT_OPENTELEMETRY_TRACING_EXPORT_OTLP_ENDPOINT` so traces go to Alloy. `values-two-node.yaml` also pins the pod to `nodeSelector.role: apps`. Postgres and Redis are pinned to `role: data`.

`replicaCount: 2` is set on the thin chart and again in `values-dev.yaml`, so the dev overlay does not collapse it back to one.

Flyway runs on startup. A healthy pricing log contains the applied migrations. The kind verification in `doc/04-m2-pricing-zones-issue-15.md` recorded 9 zones, 25 districts, 4 size classes, and 81 rate cards after the first boot.

## 10. Metrics

`application` depends on a `PricingMetrics` port. `infrastructure` implements it with Micrometer, so the domain does not import a metrics library.

| Meter | Meaning |
|---|---|
| `pricing_quotes_issued_total` | Quotes issued, tagged by service level and size class. |
| `pricing_quote_fee_LKR` | Fee distribution, p50 and p95. |
| `pricing_rate_card_selection_failures_total` | A lane with no usable card. Tagged by reason. A 4xx count would hide this, because it is a configuration error. |

Tags stay low-cardinality. A test asserts that a district, a zone pair, or a quote id is never a tag. The dashboard is `infra/observability/grafana/dashboards/pricing-overview.json`, uid `swiftdrop-pricing`. Prometheus already scrapes `/actuator/prometheus`. The Deployment template adds the `prometheus.io/scrape` annotations.

## 11. Tests and the demo

`mvn verify` in this module runs unit tests and Testcontainers tests against Postgres and Redis. The project gate is 70 percent line coverage. The M2 checklist records the suite above that gate after each phase.

`scripts/demo-m2-pricing.sh` walks an anonymous estimate, an admin rate change, a lookup that returns the original fee, and expiry. When parcel-service is running it also books with a valid quote and rejects an expired one. `.github/workflows/helm-e2e.yml` runs that script through the Ingress on a throwaway kind cluster whenever Helm, pricing-service, or the gateway changes.

A quote that was checked on kind: Colombo to Matara, 3 kg, size M, LKR 609.50, with breakdown lines that sum to the fee. The same parcel Colombo to Kandy was 725.65 and Colombo to Jaffna was 908.50, which is the border-distance pricing from the seed. Three kilograms against size S returned `422 SIZE_CLASS_WEIGHT_EXCEEDED`. An anonymous lookup returned `401`. An unknown id returned `404 QUOTE_NOT_FOUND`. A customer token on the admin rate-card path returned `403`.

## 12. File map

```text
contracts/openapi/pricing-service.v1.yaml
services/pricing-service/src/main/resources/application.yml
services/pricing-service/src/main/resources/db/migration/V1 to V17
services/pricing-service/src/main/resources/geo/          district boundaries

api/v1/QuoteController.java
api/v1/ZoneController.java
api/v1/CoverageController.java
api/v1/AddressSearchController.java
api/v1/admin/AdminRateCardController.java
api/v1/admin/AdminPricingConfigurationController.java
api/v1/admin/AdminZoneController.java
api/v1/admin/AdminSizeClassController.java
api/v1/admin/AdminRemoteAreaController.java
api/v1/admin/AdminMerchantAgreementController.java

application/command/QuoteIssuanceService.java
application/query/QuotePricingService.java
application/query/QuoteLookupService.java
application/port/out/QuoteStore.java
application/model/QuoteSnapshot.java

domain/policy/FeeCalculator.java
domain/policy/LaneChargeStrategy.java
domain/policy/LineHaulStrategy.java
domain/policy/TieredWeightStrategy.java
domain/policy/*Decorator.java

infrastructure/redis/RedisQuoteStore.java
infrastructure/persistence/                         JPA adapters
infrastructure/geo/GeoJsonDistrictLocator.java
infrastructure/geocoding/NominatimGeocoder.java

infra/helm/charts/pricing-service/values.yaml
apps/web/src/lib/pricing.ts
apps/web/src/components/pricing-form.tsx
apps/web/src/app/admin/pricing/
scripts/demo-m2-pricing.sh
```

## 13. What this service deliberately does not do

- It does not store quotes in Postgres. The issued quote is a Redis key with a TTL. The tables store the tariff, not the customer's offer.
- It does not publish Kafka events. A booked parcel is parcel-service's outbox.
- It does not let an admin edit a province or move a district. `V15` triggers reject that.
- It does not reprice a quote that was already issued.
- It does not embed demo prices in Java or in the React components. Seed SQL and the admin API are the only writers.
