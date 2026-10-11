# Blue Green Deployments

Blue/green is two layers (Architecture v2 sections 13.5 and 15.5).

- **Layer 1, the facade**, balances across environments. It knows three stable backend endpoints (`gcp-go`, `aws-python`, `azure-dotnet`) and **never knows colors**. Weights are per environment, never per color.
- **Layer 2, each environment**, does its own blue/green flip behind its stable endpoint, using that platform's native mechanism.

```mermaid
flowchart LR
  F[Facade<br/>weights per environment] --> G[gcp-go stable URL]
  F --> P[aws-python stable URL]
  F --> N[azure-dotnet stable URL]
  G --> G1[Cloud Run revision blue]
  G -.-> G2[Cloud Run revision green, tag]
  P --> P1[ECS service py-api-blue]
  P -.-> P2[ECS service py-api-green]
  N --> N1[App Service dotnet-api-blue]
  N -.-> N2[App Service dotnet-api-green]
```

## Per runtime

| Runtime | Blue / green unit | Preview before switch | Switch | Rollback |
| --- | --- | --- | --- | --- |
| Cloud Run (Go) | Revisions | Deploy with `--no-traffic --tag green`; test `https://green---<service-url>` | `gcloud run services update-traffic go-api --to-tags green=100` (or a 10/90 canary) | `update-traffic --to-revisions <blue-rev>=100` |
| ECS Fargate (Python), D-native | Two ECS services, `py-api-blue` / `py-api-green`, each with its own tunnel hostname | Update the idle service to the new task definition and test its hostname | Facade weights (ALB lab: ECS built-in blue/green) | Weight back to blue |
| App Service (.NET), D-native | Two web apps in one plan, `dotnet-api-blue` / `dotnet-api-green` on F1/B1; slots on S1+ | Deploy to the idle app and test its URL | Facade weights (F1/B1), or `az webapp deployment slot swap` (S1+) | Weight back to blue, or swap back |
| Kubernetes (kind, k3s, labs) | Blue and green Deployments (design: Argo Rollouts `blueGreen`) | Preview Service | Service selector flip (design: `kubectl argo rollouts promote`) | Flip back (design: `kubectl argo rollouts abort`) |
| Lambda (Python), alternative | Published versions behind alias `live` | Alias `green` with its own function URL | `aws lambda update-alias --name live --function-version N` | Point `live` back |

Note on AWS and Azure under D-native: F1/B1 has no deployment slots and Fargate without an ALB has no built-in blue/green, so on those two clouds the "switch" is done by giving the green endpoint facade weight. That is the one place colors become visible to the facade, as two endpoints of the same environment, and it is why the design keeps green at weight 0 except during a release.

## Release procedure (one environment at a time)

1. Set the environment's rollout flag (`POST /api/v1/facade/rollout {"backend": "<env>", "active": true}`) so cost-driven weight shifts pause for it; health-driven drains still apply. Optionally drain it to a small weight.
2. Deploy green and run smoke and contract checks against its preview URL.
3. Flip inside the environment.
4. Clear the rollout flag and restore the facade weight.
5. Bake, then move to the next environment (design order example: GCP, then Azure, then AWS).

Because all three backends implement the same contract, a bad release in one language can be routed around by setting that environment's facade weight to 0 (a `manual-override`) while the other two keep serving.

Each backend's `/healthz` and `x-app-color` header report the active color, so the audit log's `backend_color` shows which color served each request.

## In the code (PR #1)

- **Kubernetes manifests:** each backend has `<backend>-blue` (1 replica) and `<backend>-green` (0 replicas) Deployments, a stable Service selecting `version: blue`, and a `<backend>-preview` Service selecting `version: green` ([`deploy/base/go-gcp`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/deploy/base/go-gcp), [`python-aws`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/deploy/base/python-aws), [`dotnet-azure`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/deploy/base/dotnet-azure)). Argo Rollouts is not used yet.
- **AWS:** [`infra/terraform/aws/main.tf`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/infra/terraform/aws/main.tf) defines `py-api-blue` and `py-api-green` from one task definition. Both use the same `desired_count` variable (default 0), so running only blue needs a per-service count (not yet split).
- **Azure:** [`infra/terraform/azure/main.tf`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/infra/terraform/azure/main.tf) defines two Linux web apps (`hcd-dotnet-api-blue` / `hcd-dotnet-api-green` by default) with `APP_COLOR` set per app.
- **GCP:** one Cloud Run service `go-api`; revision tags are applied at deploy time, not in Terraform.
- **Facade:** the rollout flag endpoint and the "weights per environment" rule are implemented; the cloud policy file has a single endpoint per environment (green endpoints at weight 0 are planned, Setup-Plan step 63).
- Deploy workflows that perform these flips are planned; see [[CI CD Pipelines]].
