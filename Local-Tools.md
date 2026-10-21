# Local Tools

Tools installed on the Mac mini on 9 Oct 2026 (Setup-Plan Phase 1, steps 1-6), what each is used for in this repo, and how to check it. "Used by the repo" means a Makefile target, script, Tiltfile, or VS Code config calls it; other tools were installed for later phases.

## Container runtime and Kubernetes

| Tool | Used for here | Check | Typical commands |
| --- | --- | --- | --- |
| **OrbStack** (decision D-5) | Docker engine for kind, the local registry, and image builds. About 12 GB of the 24 GB RAM is given to containers (OrbStack Settings). Runs linux/amd64 images through Rosetta | `docker context show` (expect `orbstack`), `docker version` | `open -a OrbStack`, `docker ps`, `docker stats` |
| **kind** | The local cluster `hcd` ([`deploy/local/kind-config.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/deploy/local/kind-config.yaml): one control-plane node, node port 30080 (Envoy) published as Mac port 80, plus 443, containerd mirror for `localhost:5001`) | `kind version`, `kind get clusters` | `make cluster-up`, `make cluster-down` |
| **Local registry** `kind-registry` (`registry:2`) | Where Tilt pushes `localhost:5001/hcd-*` images; reachable inside kind as `kind-registry:5000` | `curl -s localhost:5001/v2/_catalog` | created by `make cluster-up` |
| **kubectl** | Everything cluster-side; `kubectl apply -k` is how Kustomize overlays are applied | `kubectl version --client`, `kubectl config current-context` (expect `kind-hcd`) | `kubectl -n hcd get pods`, `kubectl -n hcd-deps get pods`, `kubectl -n hcd logs deploy/facade` |
| **Helm** | Installs Envoy Gateway (`helm upgrade --install eg oci://docker.io/envoyproxy/gateway-helm -n envoy-gateway-system --create-namespace`) inside `make cluster-up` | `helm version`, `helm -n envoy-gateway-system list` | |
| **Kustomize** | Overlays in [`deploy/overlays/local`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/deploy/overlays/local) (`deps`, `app`, `observability`); used through `kubectl apply -k` and Tilt's `kustomize()` | `kustomize version` | `kustomize build deploy/overlays/local` (render without applying) |
| **Tilt** | Inner loop: [`Tiltfile`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/Tiltfile) builds five images (`hcd-go-gcp`, `hcd-python-aws`, `hcd-dotnet-azure`, `hcd-facade`, `hcd-frontend`), applies the local overlay, port-forwards facade 8080 and Grafana 3000, runs local resource `hcd-sync`. UI at http://localhost:10350 | `tilt version` | `tilt up`, `tilt down`, `tilt trigger <resource>` (`frontend`, `facade`, `dotnet-azure-blue`, `python-aws-blue`, `go-gcp-blue`) |
| Also installed, not used by the repo yet | skaffold, k9s, kubectx, stern, kubeconform, kube-linter, argocd, kubectl-argo-rollouts | `k9s version`, `stern --version`, `kubectl argo rollouts version`, `argocd version --client` | `k9s` and `stern -n hcd .` are handy for watching the cluster |

## Infrastructure as code and cloud CLIs

| Tool | Used for here | Check | Typical commands |
| --- | --- | --- | --- |
| **Terraform 1.16** (HashiCorp tap) | `make terraform-validate` runs `init -backend=false` + `validate` in every root under [`infra/terraform`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/infra/terraform). Validate only, never apply (no accounts yet) | `terraform -version` | `make terraform-validate`, `terraform -chdir=infra/terraform/gcp validate` |
| **OpenTofu** (optional; decision D-6 open) | Same HCL validates with `tofu`; no make target for it | `tofu -version` | `tofu -chdir=infra/terraform/aws init -backend=false && tofu -chdir=infra/terraform/aws validate` |
| **aws CLI** | Inspect SeaweedFS (S3) and DynamoDB Local through `--endpoint-url` | `aws --version` | see [[Mock Cloud Environments]] |
| **az CLI** | Inspect Azurite blobs with a connection string | `az version` | `az storage blob list ... --connection-string "UseDevelopmentStorage=true"` |
| **gcloud CLI** | Not needed for fake-gcs (use `curl` on its JSON API); the Firestore emulator runs from the gcloud `:emulators` image in the cluster | `gcloud version` | |

## Languages

| Tool | Used for here | Check | Typical commands |
| --- | --- | --- | --- |
| **Go** | `backends/go-gcp`, `facade`, `sync`, `libs/merge`, `libs/devjwt` (modules declare `go 1.22`) | `go version` | `make test-go`, `cd facade && go run ./cmd/facade` |
| **uv + Python 3.13** | `backends/python-aws` (`requires-python >= 3.12`) and the scripts. The Makefile calls `python3`, so activate a venv first | `uv --version`, `uv python find 3.13` | `uv venv --python 3.13 backends/python-aws/.venv && source backends/python-aws/.venv/bin/activate && uv pip install fastapi uvicorn boto3 pytest httpx` (this is the interpreter path VS Code expects) |
| **.NET 10 SDK** | `backends/dotnet-azure` (`net10.0`) and its xUnit tests. `make demo` skips the .NET backend if `dotnet` is missing | `dotnet --list-sdks` (expect 10.0.x) | `make test-dotnet`, `cd backends/dotnet-azure && dotnet run --no-launch-profile` |
| **Node 24** | Frontend unit tests | `node --version` | `make test-node` (`node --test frontend/*.test.js`) |
| Also installed: gh, jq, yq, trivy, cosign, syft, cloudflared, spectral, oapi-codegen, oasdiff, schemathesis, datamodel-code-generator | Not called by the repo yet (planned contract lint, image scan/sign, tunnels). `jq` is used in the examples on [[Testing Scenarios]] | `gh --version`, `jq --version`, `trivy --version`, `spectral --version` | |

## make targets ([`Makefile`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/Makefile))

| Target | What it runs |
| --- | --- |
| `test` | `test-go`, `test-python`, `test-dotnet`, `test-node`, `contract-test` |
| `test-go` | `go test ./...` in `libs/merge`, `facade`, `backends/go-gcp`, `sync` |
| `test-python` | `python3 -m pytest backends/python-aws/tests scripts/test_local_seed.py -q` |
| `test-dotnet` | `dotnet test backends/dotnet-azure/tests/DashboardApi.Tests/DashboardApi.Tests.csproj` |
| `test-node` | `node --test frontend/*.test.js`, then `node --check` on every other frontend module |
| `contract-test` | [`scripts/contract-test.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/scripts/contract-test.py); static check, plus a live call when `FACADE_URL` is set |
| `dev-token` | Prints a dev JWT ([`scripts/dev_token.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/scripts/dev_token.py)). Use `make -s dev-token` inside `$(...)` so make's command echo is not captured |
| `demo` | [`scripts/demo.sh`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/scripts/demo.sh), process mode |
| `cluster-up` | Idempotent: registry + kind cluster `hcd` (only if missing) + Envoy Gateway + `kubectl apply -k deploy/overlays/local` |
| `cluster-down` | Deletes kind cluster `hcd` and the `kind-registry` container |
| `pf-gateway` | Forwards the Envoy Service in `envoy-gateway-system` to http://127.0.0.1:8088 (foreground) |
| `pf-emulators` | Six background `kubectl port-forward`s: 9000, 4443, 10000, 8000, 8787, 18081/18080/11234 |
| `local-seed` | [`scripts/local-seed.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/scripts/local-seed.py): buckets, the DynamoDB table, fixtures into fake-gcs, SeaweedFS, and Azurite; sets dummy AWS creds itself. Run after `tilt up` |
| `sync-status` | One `hcd-sync` pass (source [`scripts/hcd-sync-env.sh`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/scripts/hcd-sync-env.sh) first, see [[Testing Scenarios]]) |
| `terraform-validate` | `init -backend=false -lockfile=readonly` + `validate` in 8 roots |
| `lint` | `gofmt -w` and `python3 -m compileall`. Note: `gofmt -w` rewrites files |

Not in the Makefile (described in the setup plan, **planned**): `contract-test BACKEND=all`.

## VS Code

- Open the multi-root workspace: `code hybrid-cloud-dashboard.code-workspace` ([file](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/hybrid-cloud-dashboard.code-workspace)). Folders: frontend, go-gcp, python-aws, dotnet-azure, facade, sync, infra, deploy, and the repo root.
- Recommended extensions ([`.vscode/extensions.json`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/.vscode/extensions.json)): `golang.go`, `ms-python.python`, `ms-python.vscode-pylance`, `charliermarsh.ruff`, `ms-dotnettools.csharp`, `ms-dotnettools.csdevkit`, `hashicorp.terraform`, `redhat.vscode-yaml`, `tilt-dev.tiltfile`. Check with `code --list-extensions`.
- Settings ([`.vscode/settings.json`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/.vscode/settings.json)): format on save, Ruff for Python, interpreter `backends/python-aws/.venv/bin/python`, Kustomization schema for `deploy/**/kustomization.yaml`.
- Tasks ([`.vscode/tasks.json`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/.vscode/tasks.json)): `test`, `demo` (background), `dev-token`, `terraform-validate`, `local-seed`. Run with *Terminal → Run Task*. Cluster, Tilt, port-forward, and sync tasks are **planned**.
- Debug ([`.vscode/launch.json`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/.vscode/launch.json)):

| Configuration | Debugger | Port | Notes |
| --- | --- | --- | --- |
| Go backend | Delve | 8081 | Add `"FIXTURES_DIR": "${workspaceFolder}/contract/fixtures"` to its `env`, otherwise snapshots return 404 (see [[Troubleshooting]]) |
| Facade | Delve | 8080 | Serves `frontend/`, injects dev tokens, uses `routing-policy.local.yaml` |
| Python backend | debugpy (uvicorn) | 8082 | Uses the venv above |
| .NET backend | coreclr | 8083 | Runs `bin/Debug/net10.0/DashboardApi.dll`; build first with `dotnet build backends/dotnet-azure` (no preLaunchTask) |

Start "Go backend", "Python backend", ".NET backend", then "Facade" to get the `make demo` stack under the debugger. Attach-to-pod configurations are **planned**.
