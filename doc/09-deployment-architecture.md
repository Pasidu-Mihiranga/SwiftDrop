# Deployment architecture: AWS, k3s, and Helm

This is the running picture of how SwiftDrop is hosted. It covers the AWS machines, the Kubernetes cluster, Helm, ConfigMaps, Secrets, and how a git push becomes a running pod.

Related documents:

| Document | What it covers |
|---|---|
| [01-architecture.md](01-architecture.md) | Services, data stores, and integration patterns |
| [10-m2-pricing-implementation.md](10-m2-pricing-implementation.md) | Pricing service design and the files that implement it |
| [deploy/01-two-node-architecture.md](deploy/01-two-node-architecture.md) | The two-node demo layout in shorter form |
| [deploy/02-phase-checklist.md](deploy/02-phase-checklist.md) | Click-by-click install order |
| [deploy/03-later-platform-node.md](deploy/03-later-platform-node.md) | Optional third node for Grafana, Loki, Tempo, and Argo CD |
| [infra/helm/README.md](../infra/helm/README.md) | Helm chart layers, kind install, and verification curls |

Terraform creates the machines. It does not install Kubernetes. k3s is installed on those machines afterwards. Helm installs SwiftDrop into that cluster.

## 1. What is deployed

SwiftDrop is a set of small services behind one gateway and one web app. Each service has its own database. The browser never calls a service directly.

```mermaid
flowchart LR
  Browser --> Ingress
  Ingress --> Web[web Next.js]
  Ingress --> GW[api-gateway]
  Ingress --> KC[Keycloak]
  Web --> GW
  GW --> Services[Java, Node, and Python services]
  Services --> PG[(Postgres)]
  Services --> RD[(Redis)]
  Services --> MG[(MongoDB)]
  Services --> K[(Kafka)]
```

| Workload | Language | Port | Store | What it owns |
|---|---|---|---|---|
| `web` | Next.js | 3000 | none | All UIs and the backend-for-frontend. Tokens stay on the server. |
| `api-gateway` | Spring Cloud Gateway | 8080 | Redis | JWT checks, routing, rate limits, CORS. |
| `user-service` | Spring Boot | 8081 | `users_db` | Profiles, addresses, courier profiles. |
| `merchant-service` | Spring Boot | 8082 | `merchants_db` | Merchant registration and Keycloak clients. |
| `pricing-service` | Spring Boot | 8083 | `pricing_db` and Redis | Zones, rate cards, fee quotes. See [10-m2-pricing-implementation.md](10-m2-pricing-implementation.md). |
| `parcel-service` | Spring Boot | 8084 | `parcels_db` and RustFS | Parcels, status machine, proof photos, outbox. |
| `dispatch-service` | Spring Boot | 8085 | `dispatch_db` | Courier assignment and run sheets. |
| `reporting-service` | Spring Boot | 8086 | `reporting_db` | Delivery statistics from Kafka events. |
| `tracking-service` | NestJS | 8090 | MongoDB `tracking` and Redis | Timeline and live tracking sockets. |
| `notification-service` | NestJS | 8091 | MongoDB `notifications` | Email and mock SMS. |
| `webhook-service` | NestJS | 8092 | MongoDB `webhooks` and Redis | Merchant webhooks, HMAC, retries. |
| `ai-assistant-service` | FastAPI | 8095 | Redis | Chat and MCP tools. |

Supporting processes inside the cluster: Postgres 16, Redis 7, Keycloak 26, Kafka (KRaft), MongoDB 7, RustFS (S3 API), Mailpit (SMTP sink). OSRM, the road router used for same-day distance, is templated and left off unless `osrm.enabled` is set. Pricing estimates the distance when `OSRM_URL` is blank and labels that distance `ESTIMATED`.

## 2. AWS infrastructure

Defined in `infra/terraform/`. The account and region notes are in `infra/terraform/README.md`. The current layout is region `ap-southeast-2` (Sydney), one availability zone, one public subnet. There is no NAT gateway and no EKS control plane.

| Resource | Terraform | What it is |
|---|---|---|
| VPC and public subnet | `infra/terraform/network.tf` | One network for both nodes. |
| Apps instance | `aws_instance.apps` in `compute.tf` | `m7i-flex.large` (2 vCPU, 8 GiB), Ubuntu 24.04 amd64, 40 GB gp3. Tag `Name=swiftdrop-apps`. |
| Data instance | `aws_instance.data` | Same size. Tag `Name=swiftdrop-data`. |
| Platform instance | `aws_instance.platform` | Created only when `platform_node` is true. Grafana, Loki, Tempo, and Argo CD. |
| Elastic IP | `aws_eip.apps`, `aws_eip.data` | One address per instance. It stays the same across stop and start. An ordinary public IP would change. |
| SSH key | `tls_private_key.ssh` and `aws_key_pair.ssh` | RSA 4096. The public half is the AWS key pair `swiftdrop-deploy`. The private half is written to `infra/terraform/swiftdrop-key.pem` and is gitignored. |

`m7i-flex.large` has a 40 percent CPU baseline and can burst. All application processes share the apps node's 2 vCPUs, so this layout is for a demo, not a load test. `values-prod.yaml` asks for autoscaling and is left unused on these two machines.

The apps Elastic IP is the public address for the web, API, auth, and Grafana hostnames. Pods still reach Postgres, Kafka, and MongoDB on private IPs. Those private IPs also survive a stop.

### SSH key

The `.pem` file is the SSH private key. It is not a second credential that has to be converted.

1. `terraform apply` generates the key and writes `infra/terraform/swiftdrop-key.pem`.
2. AWS stores only the public half. The EC2 console shows the key pair name `swiftdrop-deploy` and a fingerprint. It cannot download the private key later.
3. A laptop logs in with `ssh -i infra/terraform/swiftdrop-key.pem ubuntu@<apps_elastic_ip>`.
4. GitHub Actions uses the same private key, pasted into the repository secret `SWIFTDROP_SSH_KEY`. `.github/workflows/deploy-k3s.yml` writes that secret to `~/.ssh/swiftdrop.pem` on the runner and connects as `ubuntu` to the apps node.

If the `.pem` file is lost, the private key is still inside the Terraform state, because `tls_private_key` generated it. If the state is gone as well, the key cannot be recovered from AWS.

### Network

Ports, from `doc/deploy/01-two-node-architecture.md` and `infra/terraform/security.tf`:

| Port | Where | Who may connect |
|---|---|---|
| TCP 22 | Both nodes | The admin IP only. |
| TCP 80 and 443 | Apps node | The internet. ingress-nginx listens here. |
| TCP 6443 | Apps node | The data node. k3s agents join the API here. |
| UDP 8472 | Both ways | Flannel VXLAN between the nodes. Closed to the internet. |
| TCP 10250 | Both ways | Kubelet. Closed to the internet. |
| 5432, 6379, 27017, 9092, 9000, 8080 | Inside the cluster | Postgres, Redis, MongoDB, Kafka, RustFS, and Keycloak. Not published to the internet. |

Outbound traffic is allowed so the nodes can download packages and images.

### Public names

`infra/helm/swiftdrop/values-two-node.yaml` sets the live hostnames. Each one is an A record pointing at the apps Elastic IP.

| Host | What answers |
|---|---|
| `swiftdrop.sapunipathirana.me` | Next.js web |
| `api.swiftdrop.sapunipathirana.me` | API gateway |
| `auth.swiftdrop.sapunipathirana.me` | Keycloak |
| `grafana.swiftdrop.sapunipathirana.me` | Grafana, when that Ingress host is enabled |

TLS is turned on in this overlay with cert-manager issuer `letsencrypt-prod` and secret name `swiftdrop-tls`. The kind and laptop overlay stays on `http://*.swiftdrop.local`.

## 3. Kubernetes cluster

The cluster is k3s. The apps node is the k3s server. The data node is a k3s agent. Traefik, which k3s installs by default, is disabled (`--disable=traefik`). ingress-nginx is installed instead, because the chart Ingress uses `className: nginx`.

Nodes are labelled `role=apps` and `role=data`. `values-two-node.yaml` sets `nodeSelector` so the scheduler keeps them apart.

| Label | k3s role | Scheduled here |
|---|---|---|
| `role=apps` | server | `web`, every application service, ingress-nginx |
| `role=data` | agent | Postgres, Redis, Keycloak, Kafka, MongoDB, RustFS, Mailpit |

Pricing runs two replicas. A quote is a Redis snapshot, so either pod can answer a later lookup. That pair is the load-balancing demonstration. Every other service stays at one replica on this cluster. Parcel and tracking autoscalers are turned off in the two-node overlay, because a second JVM on a 2 vCPU node prevents startup.

Images on this cluster use `imagePullPolicy: Never`. The apps node builds the image with Docker and imports it into the k3s container store. A pull from GitHub Container Registry is not required for the demo.

A third machine, described in `doc/deploy/03-later-platform-node.md`, can hold Grafana, Loki, Tempo, and Argo CD. Application pods stay on the apps node and databases stay on the data node. Grafana is reached through the apps node's Ingress, not through a public port on the platform node.

### Local cluster

`infra/helm/kind-cluster.yaml` plus `scripts/kind-up.sh` create a one-node kind cluster for a laptop and for CI. Kind is not the AWS cluster. `scripts/kind-deploy.sh` builds images, loads them into kind, creates the Secrets from `.env`, and installs the chart. `SWIFTDROP_PROFILE=dev` (the default) installs the pricing slice. `SWIFTDROP_PROFILE=full` installs every service except the assistant, plus Kafka, MongoDB, RustFS, and Mailpit, and needs about 8 GB for the node.

## 4. How Helm is used

Helm is three layers under `infra/helm/`. M2 owns this layout.

```text
infra/helm/
  swiftdrop-service/          library chart: Deployment, Service, ConfigMap, probes, HPA
  charts/<service>/           thin chart per workload, mostly values
  swiftdrop/                  umbrella: datastores, Ingress, environment overlays
  kind-cluster.yaml           kind node, ports 80 and 443
```

### Library chart

`infra/helm/swiftdrop-service` renders nothing on its own. A library chart's `values.yaml` is not merged into charts that depend on it, so the defaults live in `templates/_defaults.tpl`. `swiftdrop-service.values` layers them in this order, last one winning:

1. Library defaults.
2. `global.defaults` from the umbrella, so one overlay can change probe timing for every service.
3. The thin chart's own values, including anything passed with `-f`.

`PORT` is taken from `containerPort`, so the process and its probes listen on the same port. The Deployment template (`templates/_deployment.tpl`) also sets:

- a non-root container
- a rolling update (`maxSurge`, `maxUnavailable`)
- environment from the service ConfigMap and from named Secrets (`envFrom`)
- a pod annotation `checksum/config` so a ConfigMap change rolls the pods
- startup, liveness, and readiness probes
- optional HorizontalPodAutoscaler
- optional `nodeSelector`

Shared probe and metrics paths the library expects:

| Runtime | Liveness | Readiness | Metrics |
|---|---|---|---|
| Java | `/actuator/health/liveness` | `/actuator/health/readiness` | `/actuator/prometheus` |
| Node and Python | `/health/live` | `/health/live` | `/metrics` |
| Web | `/` | `/` | none |

### Thin charts

Each of the twelve workloads has `infra/helm/charts/<name>/`. `Chart.yaml` depends on `swiftdrop-service`. The only template includes `swiftdrop-service.all`. Everything that makes the service different is in `values.yaml`: image, port, probe paths, replica count, and its own environment.

Pricing's chart is `infra/helm/charts/pricing-service/values.yaml`:

| Key | Value | Why |
|---|---|---|
| `image.repository` | `swiftdrop/pricing-service` | Local image name. A registry prefix comes from `global.imageRegistry`. |
| `containerPort` | `8083` | Same port as `application.yml`. |
| `replicaCount` | `2` | Either replica can serve a quote stored in Redis. |
| `secretRefs` | `swiftdrop-app-secrets` | Database and Redis passwords. |
| `config.DB_NAME` | `pricing_db` | Database created by the Postgres init ConfigMap. |
| `config.DB_USER` | `pricing_svc` | Login role for that database. |
| `config.PRICING_QUOTE_TTL` | `PT15M` | Quote lifetime, 15 minutes. |
| `config.PRICING_QUOTE_ZONE_ID` | `Asia/Colombo` | Clock used for the same-day cut-off. |
| `config.OSRM_URL` | empty | Distances are estimated until a router is configured. |

### Umbrella chart

`infra/helm/swiftdrop/Chart.yaml` depends on every thin chart with `condition: <service>.enabled`. Datastores are templates in this chart (`templates/postgres.yaml`, `redis.yaml`, `keycloak.yaml`, `kafka.yaml`, `mongodb.yaml`, `object-storage.yaml`, `mailpit.yaml`, `osrm.yaml`), not third-party subcharts. That keeps the images identical to `docker-compose.yml` and lets a kind cluster run from locally loaded images. `templates/ingress.yaml` publishes only the hosts whose workload is enabled, so a partial install never points a rule at a missing Service.

`scripts/helm-deps.sh` runs `helm dependency update` on each thin chart and then on the umbrella. Helm's own update is not recursive, so this script is required before lint, template, or install.

### Values overlays

Later files win. Nothing in these files is a password.

| File | When it is used | What it changes |
|---|---|---|
| `values.yaml` | Always the base | Every service `enabled: false`. `global.commonConfig` holds `DB_HOST`, `REDIS_HOST`, `KEYCLOAK_ISSUER`, `KEYCLOAK_JWKS_URI`, and the Kafka bootstrap address. Secret names are listed under `secrets`. |
| `values-dev.yaml` | Laptop, kind, and the first overlay of the live cluster | Turns on web, api-gateway, pricing-service, Postgres, Redis, and Keycloak. `imagePullPolicy: Never`. Startup probe allows ten minutes. Rolling update uses `maxSurge: 0` so two JVMs are not started at once on a small node. Hosts are `*.swiftdrop.local`. TLS off. |
| `values-full.yaml` | On top of dev when the whole platform is installed | Turns on the remaining services except the AI assistant, and turns on Kafka, MongoDB, RustFS, and Mailpit. Kafka topic ConfigMap name is `swiftdrop-kafka-topics`. |
| `values-prod.yaml` | A managed-infrastructure install | Pulls images by tag, turns the in-chart datastores off, enables HPAs and TLS. Not applied on the two small demo machines. |
| `values-two-node.yaml` | Live k3s, last overlay | Public hostnames, TLS, `nodeSelector`, Keycloak issuer, and the pricing tracing endpoint `http://alloy.observability.svc.cluster.local:4318/v1/traces`. Also enables the AI assistant. |

The live upgrade, from `scripts/deploy-k3s-changed.sh`, is:

```sh
helm upgrade swiftdrop infra/helm/swiftdrop \
  --namespace swiftdrop \
  -f infra/helm/swiftdrop/values-dev.yaml \
  -f infra/helm/swiftdrop/values-full.yaml \
  -f infra/helm/swiftdrop/values-two-node.yaml \
  --set keycloak.realmImport.configMapName=swiftdrop-realm
```

`global.commonConfig` is copied into every service ConfigMap. A service's own `config` map overrides a key. On the live cluster the two-node file replaces `KEYCLOAK_ISSUER` with the public HTTPS issuer, because the token's `iss` claim is the address the browser used.

## 5. ConfigMaps

ConfigMaps hold settings that are not credentials. Application pods receive them as environment variables through `envFrom`, not as mounted files. Datastore init scripts are the exception: they are mounted and executed.

| ConfigMap | Created by | What is in it |
|---|---|---|
| One per workload, name equal to the release name of that chart (for example `pricing-service`) | `infra/helm/swiftdrop-service/templates/_configmap.tpl` | `global.commonConfig` plus that chart's `config`. For pricing that is database host, port, name, and user, Redis host and port, Keycloak issuer and JWKS URI, Kafka bootstrap, quote TTL, quote time zone, OSRM URL, and on the live cluster the OpenTelemetry endpoint. |
| `postgres-init` | `infra/helm/swiftdrop/templates/postgres.yaml` | `01-create-databases.sh`, generated from `postgres.databases` in values. Creates `users_db`, `merchants_db`, `pricing_db`, `parcels_db`, `dispatch_db`, and `reporting_db`, each owned by its own login role (`pricing_svc` for pricing). The script reads `SWIFTDROP_DB_PASSWORD` and `KEYCLOAK_DB_PASSWORD` from the platform Secret at runtime. The password is not written into the ConfigMap. |
| `swiftdrop-realm` | Created before `helm upgrade`. `kind-deploy.sh` passes `--set keycloak.realmImport.configMapName=swiftdrop-realm` | The realm file `infra/keycloak/realm-swiftdrop.json`. Keycloak imports it on start. |
| `swiftdrop-keycloak-theme` | `scripts/kind-deploy.sh` from `infra/keycloak/themes/swiftdrop/login/` | Login theme properties, CSS, and logo. Keycloak does not start if this ConfigMap is missing, because the chart mounts it. |
| `swiftdrop-kafka-topics` | Full profile only, from `infra/kafka/create-topics.sh` | Mounted into a Job that creates the Kafka topics. `values-full.yaml` sets `kafka.topics.configMapName` to this name. |

Prices, zone names, and district assignments are not in a ConfigMap. They are rows in `pricing_db`, loaded by Flyway. Changing a rate is an admin API call, not a Helm change.

## 6. Secrets

Charts and values files store Secret names only. `.github/workflows/helm.yml` fails the build if a chart contains a literal password, secret, token, or API key. `scripts/kind-deploy.sh` creates the Secrets from the gitignored `.env` with `kubectl create secret generic`. On the AWS cluster the same names are created on the node before install. Production can use the cluster's secret manager, and `values-prod.yaml` still only names them.

| Secret | Read by | Keys |
|---|---|---|
| `swiftdrop-platform-secrets` | Postgres, Redis, Keycloak, and, in the full profile, MongoDB and RustFS | `POSTGRES_PASSWORD`, `SWIFTDROP_DB_PASSWORD`, `KEYCLOAK_DB_PASSWORD`, `KC_DB_PASSWORD`, `REDIS_PASSWORD`, `KC_BOOTSTRAP_ADMIN_USERNAME`, `KC_BOOTSTRAP_ADMIN_PASSWORD`, `KC_WEB_CLIENT_SECRET`, `KC_USER_SERVICE_CLIENT_SECRET`, `KC_MERCHANT_SERVICE_CLIENT_SECRET`, `KC_DEMO_MERCHANT_CLIENT_SECRET`, `KC_SEED_USER_PASSWORD`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `MONGO_ROOT_USER`, `MONGO_ROOT_PASSWORD`, `S3_ACCESS_KEY`, `S3_SECRET_KEY` |
| `swiftdrop-app-secrets` | Every application service, including pricing-service | `DB_PASSWORD`, `REDIS_PASSWORD`, `REDIS_URL`, `PII_ENCRYPTION_KEY`, `WEBHOOK_SECRET_KEY`, `KC_USER_SERVICE_CLIENT_SECRET`, `KC_MERCHANT_SERVICE_CLIENT_SECRET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `GEMINI_API_KEY`, `OPENAI_API_KEY`, `ASSISTANT_VAULT_SECRET`, and `VERTEX_CREDENTIALS_JSON` when `secrets/google-service-account.json` exists |
| `swiftdrop-web-secrets` | `web` | `AUTH_SECRET`, `AUTH_KEYCLOAK_SECRET` |
| `swiftdrop-tracking-mongo`, `swiftdrop-notification-mongo`, `swiftdrop-webhook-mongo` | Those three Node services, full profile only | `MONGO_URI` for that service's own database |
| `swiftdrop-tls` | Ingress, when TLS is enabled | Certificate issued by cert-manager. The chart does not create this Secret. |

Pricing-service mounts `swiftdrop-app-secrets`. It uses `DB_PASSWORD` and `REDIS_PASSWORD`. The username and database name come from the ConfigMap, not from the Secret.

`kind-deploy.sh` skips a key whose value is empty in `.env`, so a missing optional key is omitted rather than stored as a blank.

## 7. Ingress

`infra/helm/swiftdrop/templates/ingress.yaml` is one Ingress named `swiftdrop`.

| Host key | Dev value | Live value | Backend |
|---|---|---|---|
| `web` | `swiftdrop.local` | `swiftdrop.sapunipathirana.me` | `web` |
| `api` | `api.swiftdrop.local` | `api.swiftdrop.sapunipathirana.me` | `api-gateway` |
| `auth` | `auth.swiftdrop.local` | `auth.swiftdrop.sapunipathirana.me` | `keycloak` |
| `grafana` | `grafana.swiftdrop.local` | `grafana.swiftdrop.sapunipathirana.me` | Grafana, only when `grafana.enabled` is true |

The live overlay adds `cert-manager.io/cluster-issuer: letsencrypt-prod` and `nginx.ingress.kubernetes.io/ssl-redirect: "true"`. Both overlays set `proxy-buffer-size: 32k` so large Keycloak headers fit. `AUTH_URL` must use the same scheme as the web host, because `apps/web/src/lib/gateway.ts` marks the session cookie secure from that URL.

## 8. How a change reaches the cluster

CI runs on every branch. Continuous delivery runs only for a push to `main` or `deploy/k3s-two-node`.

| Workflow | File | What it does |
|---|---|---|
| Java CI | `.github/workflows/ci-java.yml` | `mvn verify` on Java 21. Coverage gate is 70 percent. |
| Node CI | `.github/workflows/ci-node.yml` | `pnpm` typecheck, test, and build on Node 22. |
| Python CI | `.github/workflows/ci-python.yml` | `pytest` for the shared library and the AI assistant. |
| Platform CI | `.github/workflows/ci-platform.yml` | Compose config, Keycloak realm JSON, event schemas, OpenAPI YAML. |
| Helm CI | `.github/workflows/helm.yml` | Vendor charts, lint, render dev, prod, and full, reject literal credentials. |
| Helm end to end | `.github/workflows/helm-e2e.yml` | Install on kind and run `scripts/demo-m2-pricing.sh` through the Ingress. |
| Trivy | `.github/workflows/trivy.yml` | Fixable critical vulnerabilities in dependencies and base images, and committed secrets. A failure blocks the deploy. |
| No emoji | `.github/workflows/no-emoji.yml` | Required check on `main`. |
| Release | `.github/workflows/release.yml` | Build every image, scan it, publish to GHCR with provenance and an SBOM. |
| Deploy | `.github/workflows/deploy-k3s.yml` | Wait until CI for that commit succeeds, then SSH to the apps node. |

On the apps node, `/usr/local/bin/swiftdrop-watch-deploy.sh` is `scripts/watch-k3s-deploy.sh`. It fetches the branch named by `SWIFTDROP_BRANCH`, compares it with the last deployed SHA in `/var/lib/swiftdrop/deployed-sha`, and calls `scripts/deploy-k3s-changed.sh`.

That script rebuilds only what changed:

| Changed path | What is rebuilt |
|---|---|
| `services/<name>/...` | That service, if it has a Dockerfile and a Deployment in the namespace. |
| `apps/web/...` | The web image. |
| `libs/java/...` | Every Java service. |
| `libs/node/...`, `contracts/...`, or the pnpm lockfile | The Node services and the web app. |
| `libs/python/...` | `ai-assistant-service`. |
| `infra/helm/...` | `helm upgrade` with the three live values files. No image rebuild unless a service path also changed. |

Each image is built on the node, imported into k3s, and the Deployment is restarted. The first run of the watch script only records the current commit. The next push updates the services that commit touched.

The deploy job refuses to run unless `scripts/ci-deploy-gate.py` reports success for the CI runs of that commit. The deploy workflow ignores its own run. A CI run that has not started yet is waiting, not a failure. Two matching completed polls are required so a late workflow does not appear after the gate has passed.

## 9. File map

```text
infra/terraform/compute.tf          Instances, Elastic IPs, SSH key
infra/terraform/network.tf          VPC and subnet
infra/terraform/security.tf         Security groups
infra/terraform/swiftdrop-key.pem   Private key, gitignored, created by apply
infra/helm/swiftdrop-service/       Shared Deployment, Service, ConfigMap
infra/helm/charts/                  One thin chart per workload
infra/helm/swiftdrop/               Umbrella chart and values-*.yaml
infra/helm/kind-cluster.yaml        Local kind cluster
scripts/helm-deps.sh                Vendor chart dependencies
scripts/kind-up.sh                  Create the kind cluster and ingress-nginx
scripts/kind-deploy.sh              Images, Secrets, ConfigMaps, helm upgrade
scripts/watch-k3s-deploy.sh         On the apps node: fetch the branch
scripts/deploy-k3s-changed.sh       Rebuild changed images or upgrade Helm
scripts/ci-deploy-gate.py           Decide whether CI allows a deploy
.github/workflows/                  CI, image release, and the k3s deploy
```
