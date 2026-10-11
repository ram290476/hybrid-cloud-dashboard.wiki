# Native Services vs Managed Kubernetes

**Decision D-native (9 Oct 2026, Architecture v2 section 8.2):** each backend runs on its cloud's native, non-Kubernetes managed service instead of EKS, AKS, or GKE, so no credits are spent on managed control planes. Kubernetes stays in the project where it is free: the kind cluster used for testing and k3s on the GCP always-free e2-micro for the cloud facade. Managed-Kubernetes labs are optional and same-day only.

## Runtime per backend

| Cloud / backend | D-native target | Replaces | Status |
| --- | --- | --- | --- |
| Google Cloud / Go | Cloud Run | (unchanged) | Decided |
| Azure / .NET | App Service for Linux (custom container), start on Free F1 | Container Apps (Consumption) | Decided |
| AWS / Python | ECS on Fargate (arm64, 0.25 vCPU / 0.5 GB, no ALB, cloudflared sidecar) | Lambda + function URL | Decided as Fargate; **Ram to confirm Fargate vs Lambda** |

Why each runtime (section 8.1): Go's small static binaries start fast, which suits scale-to-zero Cloud Run. .NET gets first-class tooling on Azure. On AWS, Fargate was picked over Elastic Beanstalk because there is no instance to patch, the same OCI image runs everywhere, and the task definition maps onto pod-spec ideas (containers, sidecars, CPU/memory, roles).

**Honest note on Lambda (from the doc):** Lambda + function URL is also native and non-Kubernetes, costs $0 inside a permanent free tier, scales to zero, and has aliases for blue/green. If the only goal is "avoid spending credits on managed Kubernetes", Lambda fits better. Fargate costs about $12/month and stops being covered when the AWS Free plan credits end. The repo keeps an unwired Lambda module at [`infra/terraform/aws/modules/lambda-url`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/infra/terraform/aws/modules/lambda-url).

## Native service vs managed Kubernetes, per cloud

| Aspect | GCP: Cloud Run vs GKE | Azure: App Service vs AKS | AWS: ECS Fargate vs EKS |
| --- | --- | --- | --- |
| Control-plane cost | Cloud Run none; GKE $0.10/cluster-hour, one cluster covered by the $74.40/month credit | App Service none (plan price only); AKS Free tier no fee, no SLA | ECS none; EKS $0.10/cluster-hour (about $73/month) |
| Idle cost | Cloud Run $0 (scale to zero) | F1 $0; B1 about $12.41/month; AKS system pool needs ≥4 vCPU / 4 GB, not B-series | Fargate about $11.94/month (smallest arm64 task + IPv4) |
| Scale to zero | Yes | No (F1 unloads when idle) | No (desired count 0 only manually) |
| Blue/green | Revisions with tags and traffic split | Slots on Standard+; on F1/B1 two apps + facade weights | ECS built-in blue/green needs ALB/NLB; here two services + facade weights |
| Ingress | Managed HTTPS `*.run.app` | Managed HTTPS `*.azurewebsites.net` | No built-in HTTPS URL; cloudflared sidecar via Cloudflare Tunnel |

## What changes because of D-native

- **Pipelines:** no Argo CD for the backends. Each is push-deployed by GitHub Actions with OIDC. Argo CD (or a pull timer) still applies Kustomize overlays to Kubernetes targets. See [[CI CD Pipelines]].
- **Manifests:** Kustomize overlays ([`deploy/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/deploy)) are only for kind and the k3s facade. The cloud backends are defined in Terraform. See [[Infrastructure as Code]].
- **Health checks:** the same `/healthz` and `/readyz`, wired to Cloud Run probes, App Service health check path, and the ECS container healthCheck. The facade's own active checks are unchanged.
- **Secrets:** Secret Manager refs, Key Vault references through the managed identity, SSM/Secrets Manager in the ECS task definition. No Kubernetes Secrets in the cloud.
- **Cold starts:** Cloud Run scales to zero (cold starts); App Service F1 unloads when idle; Fargate tasks always run (no cold starts, always billed).
- **Kubernetes learning** (pods, Services, Gateway API, rollouts) continues on kind and k3s, and in optional labs. The lab roots [`infra/terraform/labs/{eks,aks,gke}`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/infra/terraform/labs) are validate-only and not referenced by the cloud roots.

## In the code (PR #1)

- [`infra/terraform/gcp/main.tf`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/infra/terraform/gcp/main.tf): `google_cloud_run_v2_service.go_api` with `min_instance_count = 0`, `max_instance_count = 2`.
- [`infra/terraform/aws/main.tf`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/infra/terraform/aws/main.tf): ECS cluster `hcd`, ARM64 task definition `py-api` (256 CPU / 512 MB, `api` + `cloudflared` containers), services `py-api-blue` and `py-api-green` with `desired_count` default 0, `assign_public_ip = true`, no ALB.
- [`infra/terraform/azure/main.tf`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/infra/terraform/azure/main.tf): Linux plan `hcd-plan` on `F1`, web apps for blue and green, `always_on = false`.
