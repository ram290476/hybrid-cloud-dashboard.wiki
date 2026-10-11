# Architecture Overview

## Components

| Component | Language / runtime | Cloud | Code |
| --- | --- | --- | --- |
| Shared UI | Zero-build JavaScript ES modules (from `investor-dashboard` `apps/web`) plus the `hybrid.html` operations page | One static copy per cloud plus Cloudflare Pages (see [[Frontend Hosting per Cloud]]) | [`frontend/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/frontend) |
| API contract | OpenAPI 3.1 | n/a | [`contract/openapi.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/contract/openapi.yaml) |
| `gcp-go` backend | Go, `net/http` | Google Cloud Run (scale to zero) | [`backends/go-gcp`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/backends/go-gcp) |
| `aws-python` backend | Python, FastAPI + uvicorn | AWS ECS on Fargate, arm64, cloudflared sidecar, no ALB | [`backends/python-aws`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/backends/python-aws) |
| `azure-dotnet` backend | .NET 10, ASP.NET Core minimal APIs | Azure App Service for Linux, F1 plan, two apps (blue/green) | [`backends/dotnet-azure`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure) |
| Facade | Go policy engine + reverse proxy; Envoy config kept as the data-plane option | Cloud: k3s on the GCP always-free e2-micro behind Cloudflare Tunnel (planned) | [`facade/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/facade) |
| Sync | Go, `hcd-sync` | Ram's Mac mini (launchd), not a cloud | [`sync/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/sync) |
| Shared Go libraries | Field-level merge, dev JWT | n/a | [`libs/merge`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/libs/merge), [`libs/devjwt`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/libs/devjwt) |
| Infrastructure | Terraform / OpenTofu HCL | gcp, aws, azure, cloudflare roots | [`infra/terraform`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/infra/terraform) |

## Request path

```mermaid
flowchart LR
  U[Browser] -->|static files| FE["Frontend copies<br/>CloudFront+S3 / Static Web Apps /<br/>Firebase Hosting / Cloudflare Pages"]
  U -->|"/api/v1/*"| CF[Cloudflare DNS + Tunnel]
  CF --> FA["Facade<br/>(k3s on GCP e2-micro)<br/>health, policy, audit"]
  FA -->|"x-facade-key + JWT"| GO["gcp-go<br/>Go on Cloud Run"]
  FA --> PY["aws-python<br/>Python on ECS Fargate"]
  FA --> NET["azure-dotnet<br/>.NET on App Service"]
  GO --> GCS[(Cloud Storage<br/>+ Firestore)]
  PY --> S3[(S3<br/>+ DynamoDB)]
  NET --> BLOB[(Blob Storage<br/>+ Cosmos DB)]
  SYNC["hcd-sync<br/>(Mac mini)"] <-->|"prefs/&lt;sub&gt;.json"| GCS
  SYNC <--> S3
  SYNC <--> BLOB
  FA -.->|"JSON audit log"| LOG[(Audit store / Grafana Cloud)]
  COG[Amazon Cognito] -.->|"JWT (issuer, JWKS)"| U
```

1. The browser loads the static UI from the nearest frontend copy. Static files never pass through the facade, because the e2-micro has only 1 GB/month of free egress.
2. Every API call goes to one public API name (`api.example.com` in the design; the domain is still open) that reaches the facade.
3. The facade matches the path to a route in the routing policy, chooses one of the three backends by weight, forwards the request, retries an idempotent request once on another backend if the first fails, and writes one audit record. See [[Traffic Facade and Routing Policies]].
4. The backend validates the user's JWT, reads or writes only its own cloud's stores, and returns identity headers (`x-backend-env`, `x-backend-lang`, `x-backend-runtime`, `x-app-color`, `x-app-version`, `x-data-version`) that the facade copies into the audit record.
5. `hcd-sync` merges preference documents across the three object stores. See [[Data Storage and Sync]].

## Shared everywhere, different per target

Architecture v2 section 12 puts four things on the "identical everywhere" side:

1. The OpenAPI contract and its tests.
2. One OCI image per backend, built once and run unchanged everywhere.
3. The runtime contract every image honours: listen on `$PORT`, `/healthz` `/readyz` `/version`, JSON logs, configuration only from environment variables.
4. The facade and its policy file format.

What differs per target is a thin adapter: Kustomize overlays for Kubernetes ([`deploy/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/deploy)) and Terraform for the serverless services ([`infra/terraform`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/infra/terraform)).

## Where the design and the code differ (PR #1)

- The cloud facade on k3s is design only. The repo has the facade binary and a sample Envoy config ([`facade/envoy/envoy.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/envoy/envoy.yaml)); there is no k3s overlay or e2-micro Terraform yet.
- Firestore and Cosmos DB clients are not wired. The backends keep preferences in their object store (`prefs/<sub>.json`). See [[Data Storage and Sync]].
- Cognito validation is not implemented; only the dev HMAC issuer works. See [[Identity and Auth]].
- OpenTelemetry SDKs are not linked yet. See [[Observability]].
