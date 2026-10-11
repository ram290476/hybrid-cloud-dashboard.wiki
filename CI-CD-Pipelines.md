# CI CD Pipelines

## Design (Architecture v2 section 14)

- **CI:** GitHub Actions. Build each image once, tag by git SHA, refer to it by digest afterwards; scan (Trivy), SBOM (Syft), keyless signing (cosign with the CI OIDC identity), path-filtered workflows per backend.
- **No long-lived cloud keys:** GitHub's OIDC token (`permissions: id-token: write`) is exchanged for short-lived credentials: AWS IAM role trusting the GitHub OIDC provider, Azure Entra app with a federated credential, GCP Workload Identity Federation. Trust restricted to repo, branch, and environment.
- **CD for the cloud backends (D-native) is push from GitHub Actions**, gated by GitHub environments with required reviewers; Terraform owns the service definitions and the pipeline only changes the image digest and the traffic split:
  - Cloud Run: `gcloud run deploy go-api --image <digest> --no-traffic --tag green`, smoke-test the tag URL, `gcloud run services update-traffic go-api --to-tags green=100`.
  - ECS Fargate: `aws ecs register-task-definition` with the new digest, `aws ecs update-service --service py-api-green`, wait for steady state, smoke-test the green tunnel hostname, shift facade weights.
  - App Service: deploy the digest to the idle color app (`az webapp config container set -n dotnet-api-green ...`), smoke-test its `azurewebsites.net` URL, shift facade weights.
- **CD for Kubernetes targets is GitOps pull:** Argo CD in kind (and any lab) pulls `deploy/overlays/*`; the 1 GB facade VM is too small for Argo CD, so it pulls its overlay with a `kubectl apply -k` timer or Flux's source + kustomize controllers.
- **Contract gate:** every backend's contract suite must pass before deploy; an ephemeral kind cluster in CI runs integration tests on every PR.
- **Release order:** one environment at a time with a bake period (see [[Blue Green Deployments]]). Rollback is a weight change in the facade plus the platform's own revert.
- **Pin actions** to commit SHAs; least-privilege OIDC role per environment.
- Repo is public (D-1): unlimited free standard-runner minutes, and Cloud Run, Fargate, and App Service can pull public GHCR images without credentials. Secrets never live in the repo; secret scanning on.

```mermaid
flowchart LR
  PR[PR / push] --> CI[ci.yml<br/>make test<br/>terraform validate]
  CI --> M[main]
  M --> R["release.yml (manual)<br/>OIDC per cloud"]
  R -->|planned| GCP[gcloud run deploy<br/>tag green, shift]
  R -->|planned| AWS[ecs update-service<br/>py-api-green]
  R -->|planned| AZ[az webapp<br/>dotnet-api-green]
```

## In the code (PR #1)

| Workflow | Trigger | What it does |
| --- | --- | --- |
| [`ci.yml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/.github/workflows/ci.yml) | every push and pull request | Job `test`: Go 1.22, Python 3.12, Node 22, .NET 10.0.x; installs `fastapi uvicorn boto3 pytest httpx`; runs `make test` (Go tests for libs/merge, facade, go-gcp, sync; pytest; dotnet test; `node --test frontend/*.test.js`; static contract check). Job `terraform`: Terraform 1.9.8, `make terraform-validate`. Permissions `contents: read`. Actions pinned to commit SHAs |
| [`release.yml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/.github/workflows/release.yml) | `workflow_dispatch` with input `cloud` = gcp / aws / azure; runs only on `refs/heads/main` | Permissions `id-token: write`. **Gated:** exits before any cloud call unless the repo variable for that cloud is set (`GCP_WORKLOAD_IDENTITY_PROVIDER`, `AWS_ROLE_ARN`, `AZURE_CLIENT_ID`). No deploy steps yet; no stored cloud keys |

OIDC on the cloud side: the AWS OIDC provider and role `hcd-github-actions` and the GCP Workload Identity pool `hcd-github` are in Terraform (validate-only); the GCP provider and the Azure federated credential are not yet. See [[Infrastructure as Code]].

### Planned (design, not in the repo)

- Image build/push, scan, SBOM, and signing jobs; per-backend deploy workflows (`deploy-gcp.yml`, `deploy-aws.yml`, `deploy-azure.yml`, `facade.yml`) and `contract.yml` with Schemathesis and golden tests in kind.
- GitHub environments (`gcp-prod` etc.) with required reviewers and branch protection requiring CI and contract checks (Setup-Plan step 16).
- Argo CD for kind, and the pull timer for the k3s facade.
