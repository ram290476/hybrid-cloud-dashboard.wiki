# Hybrid Cloud Dashboard

One operations UI, three backends in three languages on three clouds, one traffic facade in front of them, and a small sync service that keeps user preferences converged. The project is both a working dashboard and a research platform for comparing Go on Google Cloud Run, Python on AWS ECS Fargate, and .NET on Azure App Service on identical requests.

These pages describe the architecture. They are sourced from *Hybrid Cloud Architecture v2* (9 Oct 2026) and the code on branch [`cursor/hybrid-cloud-v2-4a4d`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d) (draft PR #1).

## In one paragraph

The shared static UI ([`frontend/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/frontend), copied from `ram290476/investor-dashboard`) calls one API, `/api/v1`, described by [`contract/openapi.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/contract/openapi.yaml). Three backends implement that contract: Go ([`backends/go-gcp`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/backends/go-gcp)) for Cloud Run, Python ([`backends/python-aws`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/backends/python-aws)) for ECS Fargate, and .NET ([`backends/dotnet-azure`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure)) for App Service. A Go facade ([`facade/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/facade)) health-checks them, picks a backend per request from a cost/performance routing policy, and writes one JSON audit record per request. Each backend keeps data in its own cloud's object store; `hcd-sync` ([`sync/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/sync)), running on Ram's Mac mini, merges preference documents field by field across the three stores.

## Pages

| Page | What it covers |
| --- | --- |
| [[Architecture Overview]] | Components, request path, diagram |
| [[Polyglot Backends and API Contract]] | The three backends, the OpenAPI contract, the runtime contract |
| [[Native Services vs Managed Kubernetes]] | Decision D-native and the runtime chosen per cloud |
| [[Traffic Facade and Routing Policies]] | Health checks, routing policies, retries, audit log |
| [[Blue Green Deployments]] | Two-layer blue/green: facade weights per environment, color flip inside each |
| [[Data Storage and Sync]] | Object store + KV per cloud, hcd-sync, field-level merge |
| [[Identity and Auth]] | Cognito, JWT validation, facade key |
| [[Frontend Hosting per Cloud]] | One frontend copy per cloud plus Cloudflare Pages |
| [[Observability]] | OpenTelemetry conventions, Grafana Cloud free tier |
| [[Infrastructure as Code]] | Terraform/OpenTofu roots per cloud |
| [[CI CD Pipelines]] | GitHub Actions, OIDC, release gating |
| [[Cost and Free Tiers]] | Verified free allowances and what is paid |
| [[Decisions Log]] | D-1 to D-6, D-native, open items |

## Local setup (Mac)

| Page | What it covers |
|---|---|
| [[Local Development]] | Overview of developing locally on the Mac |
| [[Local Tools]] | Tools installed on the Mac and what each is for |
| [[Running Locally]] | Running the app as plain processes and in the kind cluster |
| [[Operations Tabs]] | Data health, Logs, and Alerts on the Operations page |
| [[Local Ports]] | Host, cluster, and dependency ports, plus the 8080/8081 host reservation |
| [[Dash Import]] | `make dash-import`: copy investor-dashboard serving data into the three local stores |
| [[Mock Cloud Environments]] | Emulators standing in for AWS, Azure and GCP |
| [[Testing Scenarios]] | Routing, blue/green, outage and sync tests |
| [[Troubleshooting]] | Common local problems and fixes |

## Status

Draft PR #1 is code plus validate-only infrastructure. No cloud account has been deployed to. Every account id, token, and hostname in the repo is a placeholder. Where the design and the code differ, each page says which is which; "planned" means it is in the design document but not yet in the code.
