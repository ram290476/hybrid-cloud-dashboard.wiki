# Decisions Log

Decisions recorded in *Hybrid Cloud Architecture v2* (section 17.7) and the setup plan, all dated **9 October 2026**, plus how PR #1 reflects them.

| ID | Decision | Rationale | Reflected in code |
| --- | --- | --- | --- |
| **D-1** | Repository is **public** | Unlimited free standard-runner Actions minutes; public GHCR images pullable by Cloud Run, Fargate, and App Service without credentials. Secrets never live in the repo | Repo is public; placeholders only; actions pinned to SHAs |
| **D-2** | A **new AWS account** on the Free plan, dedicated to this project (not the investor-dashboard account `308639168050`). **Action pending: not created yet** | Isolation and Free plan credits. Holds the Python backend, its S3 bucket and DynamoDB table, ECR, the CloudFront frontend copy, the OIDC role, and the hcd-sync user. Recommended: a new Cognito user pool there | Terraform has placeholder account id `000000000000` and a new Cognito pool |
| **D-3** | Preference writes allowed in **all three clouds**, with **field-level merge**, synced by hcd-sync | Confirms the Section 16 design | Merge implemented in Go, Python, .NET with shared vectors; hcd-sync merges `prefs/<sub>.json` (see [[Data Storage and Sync]]) |
| **D-4** | One neutral observability backend: **Grafana Cloud free tier**; logs, metrics, traces via OTLP. Grafana Cloud setup becomes required | One place to compare the three backends with identical conventions | Collector/LGTM manifests exist; OTel SDKs not linked yet (see [[Observability]]) |
| **D-5** | Local container runtime **OrbStack**; Colima is the open-source alternative | Lowest overhead on Apple silicon | n/a (tooling) |
| **D-6** | Terraform vs OpenTofu: **STILL OPEN** | Both are supported | HCL validates with both (`required_version >= 1.6.0`) |
| **D-native** | Production backends use **native non-Kubernetes services**: Go on Cloud Run, .NET on App Service for Linux (F1 first), Python on ECS Fargate. Managed-Kubernetes labs optional and same-day. Kubernetes stays in kind and the k3s facade | No credits spent on managed control planes (section 8.2) | Terraform roots target Cloud Run, ECS Fargate, App Service; lab roots separate (see [[Native Services vs Managed Kubernetes]]) |

Also resolved: the Mac mini has 24 GB RAM (OrbStack exposes about 12 GB to containers), enough for the full test stack. Frontend hosting is one copy per cloud plus Cloudflare Pages (see [[Frontend Hosting per Cloud]]).

## Superseded

| Was | Superseded by | Kept as |
| --- | --- | --- |
| Python on Lambda + function URL | D-native (ECS Fargate) | Cheaper alternative; unwired module `infra/terraform/aws/modules/lambda-url` |
| .NET on Container Apps (Consumption) | D-native (App Service) | Cheaper Azure alternative with better blue/green |
| ingress-nginx | Envoy Gateway (Gateway API) | ingress-nginx was retired in March 2026 |

## Open items

1. **AWS runtime confirmation:** ECS Fargate is recorded as decided (about $11.94/month from credits), but Lambda + function URL is $0 inside its permanent free tier and fits the cost goal better. Ram to confirm.
2. **Terraform or OpenTofu** as the tool of record (D-6).
3. **Domain name**, and whether `app.example.com` should pay for health-checked failover (Cloudflare Load Balancing or Route 53; not priced).
4. **New AWS account id** for Cognito and the Python backend (D-2 action pending).
5. Code follow-ups found while writing this wiki (not decisions, but they affect the design as written):
   - Sticky `/api/v1/prefs` routing is inactive because of a `jwt-sub` vs `jwt_sub` mismatch (see [[Traffic Facade and Routing Policies]]).
   - Terraform region defaults (`us-central1`, `us-west-2`, `eastus`) differ from the design's regions (`us-west1`, `us-west-1`, `westus2`) (see [[Infrastructure as Code]]).
   - Firestore and Cosmos DB clients, Cognito JWKS validation, and OpenTelemetry SDKs are stubbed or not linked.
