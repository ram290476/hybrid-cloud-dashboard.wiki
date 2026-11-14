# Frontend Hosting per Cloud

The UI is one static build: [`frontend/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/frontend), zero-build JavaScript ES modules copied from `ram290476/investor-dashboard` `apps/web`, plus the operations page [`hybrid.html`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/frontend/hybrid.html) in the same Industrial Dark theme (`theme.js`, IBM Plex, `styles.css`). Design references are in [`frontend/design-ref/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/frontend/design-ref).

The shared UI is synced from investor-dashboard `28afeec` ([#75](https://github.com/ram290476/hybrid-cloud-dashboard/pull/75), merge `b7eeff2` on `cursor/hybrid-cloud-v2-4a4d`, [#74](https://github.com/ram290476/hybrid-cloud-dashboard/issues/74)). The previous sync was `f9805e4` (#73). A Research payload that includes the November headline cards shows gross profit and operating income, the pattern labels, and Pending review. The local fixture has no `deep_dive` document, so Tesla still has no Research tab and Analysis still shows the empty income-statement note.

![Tesla Overview after the 28afeec sync](images/issue-74-overview.png)

![Analysis empty income statement](images/issue-74-analysis.png)

![Hybrid operations](images/issue-74-operations.png)

Account settings stays open across a theme change. Overview can hide the macro column. Analysis still shows Revenue Flow when the local fixture has no income statement. The operations page still shows backend health, weights, routing, and the audit log.

![Settings stays open](images/issue-68-settings.webp)

![Overview macro column hidden](images/issue-68-overview.webp)

![Revenue Flow empty state](images/issue-68-revenue-flow.webp)

![Hybrid operations](images/issue-68-operations.webp)

Each cloud hosts its own copy using that cloud's equivalent of the S3 + CloudFront pattern, and Cloudflare Pages is a neutral copy (Architecture v2 section 11.1). Every copy is the same build; only `config.json` differs (its own hostname for the Cognito callback; the same `apiBaseUrl` pointing at the facade). See [`frontend/config.example.json`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/frontend/config.example.json).

## Recommended copy per cloud

| Hostname (design) | Hosting | Free limits (verified 9 Oct 2026) | Main catch |
| --- | --- | --- | --- |
| `aws.app.example.com` | S3 (private, Origin Access Control) + CloudFront | Always-free 1 TB + 10M requests/month (pay-as-you-go), or the flat-rate Free plan (1M requests, 100 GB, no overage) | ACM certificate must be in us-east-1; set the Cloudflare record DNS-only |
| `azure.app.example.com` | Azure Static Web Apps Free | 100 GB/month bandwidth per subscription, 2 custom domains, 250 MB per environment, free SSL | Hard cutoff when the 100 GB is used; no SLA |
| `gcp.app.example.com` | Firebase Hosting (Spark) | 10 GB storage, 360 MB/day transfer, custom domain + SSL | Spark pauses the site for the rest of the day at the limit |
| `app.example.com` | Cloudflare Pages (neutral default) | Unlimited static requests and bandwidth, 500 builds/month | Not a cloud-native edge |

Kept as time-boxed labs because they cost money even idle: Azure Blob static website + Front Door Standard (about $35/month base) and GCS + Cloud CDN + external Application Load Balancer (about $18.25/month for the forwarding rule). Azure CDN classic is closed to new profiles and is not an option.

## How the copies reach the API

- **Static files never go through the facade.** The facade on the e2-micro has 1 GB/month of free egress, so it serves only `/api/*`.
- Every copy calls the same API base, `https://api.example.com/api/v1` in the design.
- Design option: each copy sends `x-frontend-origin: aws|azure|gcp|neutral` and a facade route option `prefer: same_cloud` keeps a cloud's frontend users on that cloud's backend for an end-to-end single-cloud measurement. **Planned**, not in the facade code.
- All hostnames are DNS-only records in Cloudflare with each provider's managed certificate.
- One name with health-checked failover across copies needs Cloudflare Load Balancing or Route 53 (not priced; open decision). The free alternative is a one-line Terraform change of the `app` CNAME.
- Every frontend hostname goes into the Cognito app client's callback/logout URLs and the CORS allow-list (see [[Identity and Auth]]).

## In the code (PR #1)

- The frontend source and its unit tests (`frontend/*.test.js`) are in the repo; container image for Kubernetes targets: [`frontend/Dockerfile`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/frontend/Dockerfile) (unprivileged nginx on 8080, config in [`deploy/base/frontend/default.conf`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/deploy/base/frontend/default.conf)).
- Cloudflare: [`infra/terraform/cloudflare/main.tf`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/infra/terraform/cloudflare/main.tf) has one DNS-only CNAME (`app` → facade target, TTL 120).
- **Planned:** Terraform and deploy workflows for CloudFront + S3, Static Web Apps, Firebase Hosting, and Cloudflare Pages; the four frontend hostnames.

GitHub Actions minutes for these deploys are free and unlimited on standard runners because the repo is public (decision D-1).
