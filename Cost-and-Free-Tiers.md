# Cost and Free Tiers

Figures are from *Hybrid Cloud Architecture v2*, checked against official pricing pages on **9 October 2026**. Prices change; re-check before relying on them. "Not verified" means the document could not confirm it.

## Principle

Managed Kubernetes is rarely free: even with a free or credited control plane you pay for nodes, load balancers, public IPs, disks, and egress. So production backends use native services with real free allowances (decision D-native), Kubernetes runs where it is free (local kind, k3s on the GCP e2-micro), and the facade's `free-tier-first` policy routes to whichever backend is still inside its allowance.

## Compute

| Backend / piece | Service | Free allowance | After the allowance / steady cost |
| --- | --- | --- | --- |
| Go | Cloud Run | 2M requests, 180,000 vCPU-s, 360,000 GB-s per month | Scale to zero, so $0 idle |
| Python (D-native) | ECS on Fargate, arm64, 0.25 vCPU / 0.5 GB | **None** (paid from AWS Free plan credits: $100 + up to $100, max 6 months) | $0.03725/vCPU-h + $0.00409/GB-h (us-west-1) ≈ $8.29/month per running task + $3.65 public IPv4 ≈ **$11.94/month** |
| Python (alternative) | Lambda + function URL | Always free: 1M requests + 400,000 GB-s per month; function URLs add no charge | $0 at this project's traffic |
| .NET (D-native) | App Service Linux F1 | $0: 60 CPU-minutes/day, 1 GB memory, no Always On, no slots, `azurewebsites.net` only | B1 $0.017/h ≈ $12.41/month; S1 (slots) $0.08/h ≈ $58.40/month |
| .NET (alternative) | Container Apps (Consumption) | 180,000 vCPU-s, 360,000 GiB-s, 2M requests per month | Per-second usage |
| Facade | k3s on GCP e2-micro (us-west1/us-central1/us-east1) | 1 e2-micro, 30 GB disk, **1 GB egress/month** from North America | Whether its external IPv4 is billed was not verified |
| Labs | EKS / GKE / AKS | EKS none ($0.10/cluster-hour ≈ $73/month); GKE one cluster fee covered by a $74.40/month credit; AKS Free tier no control-plane fee but nodes must be ≥4 vCPU / 4 GB, not B-series | Same-day labs only, then destroy |

Headroom arithmetic (not a price): Cloud Run's 180,000 vCPU-s is 50 hours of 1-vCPU request time per month; a personal dashboard is far below it.

## Data

| Store | Free allowance |
| --- | --- |
| DynamoDB | 25 GB + 25 WCU / 25 RCU per month, provisioned capacity on the Standard class only (the Terraform table is PROVISIONED 1/1) |
| Firestore | 1 GiB, 50,000 reads / 20,000 writes / 20,000 deletes per day, 10 GiB egress per month |
| Cosmos DB | First 1,000 RU/s and 25 GB for the life of one opted-in account per subscription (not serverless); Terraform sets `free_tier_enabled = true` |
| Cloud Storage | 5 GB-months regional, 5,000 Class A / 50,000 Class B ops, 100 GB egress from North America |
| S3, Blob | Free amounts on current plans not verified; data here is megabytes |

## Edge, frontend, observability, CI

| Item | Free allowance |
| --- | --- |
| CloudFront | Always-free 1 TB + 10M requests/month, or flat-rate Free plan (1M requests, 100 GB, no overage) |
| Azure Static Web Apps Free | 100 GB/month bandwidth per subscription (hard cutoff) |
| Firebase Hosting (Spark) | 10 GB storage, 360 MB/day transfer |
| Cloudflare Pages | Unlimited static requests and bandwidth, 500 builds/month |
| Grafana Cloud Free | 10k active series, 50 GB logs, 50 GB traces, 50 GB profiles per month, 14-day retention, 3 users |
| GitHub Actions | Unlimited standard-runner minutes for a public repo |

## What costs money in the current design

- **ECS Fargate, about $12/month**, from credits while they last. It stops being covered when the Free plan credits end, and a Free plan account closes after 6 months unless upgraded. Lambda would be $0. Still open for Ram to confirm.
- App Service B1 (about $12.41/month) only if F1's cold starts or daily CPU cap hurt measurements.
- Optional labs: ECS + ALB (about $37.60/month before LCUs), Blob + Front Door (about $35/month), GCS + Cloud CDN + ALB (about $18.25/month), managed Kubernetes clusters.

## Guardrails

- **In the facade policy** ([`facade/policy/routing-policy.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/policy/routing-policy.yaml)): per-backend `free_tier` (requests and threshold 80%), `hard_cap_monthly_usd: 5` per backend, a $50 monthly `budget` with alerts at 50/80/100% and `on_exceed: lowest-cost`. The cost figures in the policy are illustrative unit prices, not bills. See [[Traffic Facade and Routing Policies]] for which guardrails are wired today.
- **In each cloud, independently of the facade:** AWS Budgets and free-tier alerts (raise to about $15 with Fargate), Azure Cost Management budgets, GCP budget alerts (the GCP root creates a $50 budget when `billing_account` is set).
- The facade cannot see fixed costs (IPv4, plans, idle tasks); routing only changes the variable part.
