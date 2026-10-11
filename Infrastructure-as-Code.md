# Infrastructure as Code

All cloud infrastructure is HCL under [`infra/terraform/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/infra/terraform), one root module per provider. The code is written so that **both Terraform and OpenTofu** validate it (`required_version >= 1.6.0`); which one is the tool of record is still open (decision D-6). Terraform 1.16 is what is installed on Ram's Mac today; CI pins Terraform 1.9.8.

**Status: validate only.** Do not apply from this repo until the new cloud accounts exist. Providers are configured with placeholder credentials and `skip_*` flags so `init` and `validate` run without accounts. Every id, token, and name default is a placeholder.

## Roots

| Root | What a later apply would create | Provider |
| --- | --- | --- |
| [`gcp`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/infra/terraform/gcp) | Cloud Run v2 service `go-api` (min 0 / max 2 instances, 1 vCPU / 512Mi), buckets `<serving>` and `<serving>-reference`, Firestore Native database `hcd`, Workload Identity pool `hcd-github`, a $50 billing budget only when `billing_account` is set | `hashicorp/google ~> 5.45` |
| [`aws`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/infra/terraform/aws) | ECS cluster `hcd`, ARM64 Fargate task definition `py-api` (256 CPU / 512 MB; containers `api` and `cloudflared`), services `py-api-blue` and `py-api-green` (`desired_count` default 0, public IP, no ALB), S3 serving bucket, DynamoDB `hcd-prefs` (PROVISIONED 1/1, key `user_sub`), Cognito pool `hcd` + SPA client, GitHub OIDC provider and role `hcd-github-actions` trusted for `repo:ram290476/hybrid-cloud-dashboard:*` | `hashicorp/aws ~> 5.70` |
| [`aws/modules/lambda-url`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/infra/terraform/aws/modules/lambda-url) | Lambda `py-api` (image, arm64, 512 MB) + function URL. **Not called by the AWS root**; documented alternative to Fargate | aws |
| [`azure`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/infra/terraform/azure) | Resource group `hcd`, Linux App Service plan `hcd-plan` (F1), two Linux web apps (blue, green; `always_on = false`, `WEBSITES_PORT=8080`), storage account + private container `hcd-serving`, Cosmos DB account with `free_tier_enabled = true` (Session consistency), user-assigned identity `hcd-app` | `hashicorp/azurerm ~> 3.117` |
| [`cloudflare`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/infra/terraform/cloudflare) | One DNS-only CNAME (`app` → facade target, TTL 120). Health-checked failover is not turned on | `cloudflare/cloudflare ~> 4.45` |
| [`labs/{eks,aks,gke}`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/infra/terraform/labs) | Managed-Kubernetes lab sketches. Not referenced by the cloud roots; never applied for the portfolio deploy (D-native) | per cloud |

Provider lock files (`.terraform.lock.hcl`) are committed for each root.

## Validation

`make terraform-validate` loops over `gcp`, `aws`, `azure`, `cloudflare`, `aws/modules/lambda-url`, `labs/eks`, `labs/aks`, `labs/gke`, running `init -backend=false` and `validate` in each ([`Makefile`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/Makefile)). CI runs the same target ([`.github/workflows/ci.yml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/.github/workflows/ci.yml)).

## State

Design (Setup-Plan step 17): each cloud's root keeps state in that cloud's own object store: GCS for `gcp`, S3 with `use_lockfile` for `aws`, an Azure Storage container for `azure`; Cloudflare state next to GCP's. Versioning on, public access off. In the repo these are commented examples (`backend.tf.example` in [`gcp`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/infra/terraform/gcp/backend.tf.example), [`aws`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/infra/terraform/aws/backend.tf.example), [`azure`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/infra/terraform/azure/backend.tf.example)); the default is local state.

## Gaps and differences from the design

- **Region defaults differ from the design document.** Code: GCP `us-central1`, AWS `us-west-2`, Azure `eastus`. Design: Cloud Run and the e2-micro in `us-west1`, AWS `us-west-1`, Azure `westus2`. Set the variables before any apply.
- Not yet in Terraform: GCP Workload Identity *provider* and service accounts, Cloud Run invoker IAM, Artifact Registry, Secret Manager; ECS execution role separate from the task role, CloudWatch log group, SSM parameters, ECR; Azure Key Vault, identity assignment to the web apps, Entra federated credential; Cosmos database/container; the k3s facade VM; frontend hosting (CloudFront/S3, Static Web Apps, Firebase Hosting, Cloudflare Pages).
- The cloudflared container's tunnel token is the literal `placeholder`; the design reads it from SSM/Secrets Manager.
- Blue and green ECS services share one `desired_count` variable.
- The AWS role trust allows any ref of the repo (`repo:ram290476/hybrid-cloud-dashboard:*`); the design restricts trust to repo, branch, and environment.
