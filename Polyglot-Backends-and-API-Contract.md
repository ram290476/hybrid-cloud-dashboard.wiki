# Polyglot Backends and API Contract

Three backends implement one contract. Each is written in the language that fits its cloud and uses that cloud's native services, so the facade can compare them on identical requests (Architecture v2, section 15). A Node.js backend is a possible later addition and is not in scope.

## The contract

Source: [`contract/openapi.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/contract/openapi.yaml) (OpenAPI 3.1).

| Path | Method | Auth | Purpose |
| --- | --- | --- | --- |
| `/healthz` | GET | none | Process alive; returns backend, lang, runtime, color, version, data_version |
| `/readyz` | GET | none | Store reachable (503 problem+json if not) |
| `/version` | GET | none | Same identity payload as `/healthz` |
| `/api/v1/dashboard` | GET | Bearer JWT | Serving snapshot `serving/dashboard.json` |
| `/api/v1/status` | GET | Bearer JWT | Serving snapshot `serving/status.json` |
| `/api/v1/chart/{ticker}` | GET | Bearer JWT | Serving snapshot `serving/chart/<ticker>.json` |
| `/api/v1/prefs` | GET, PUT | Bearer JWT | The caller's preferences; PUT returns 409 on a version conflict |

- Errors use one shape, `application/problem+json`.
- `PUT /api/v1/prefs` is optimistic: the body carries the `version` the client read; a stale version gets `409 version conflict`. The write is applied field by field with the shared merge rules (see [[Data Storage and Sync]]).
- The facade adds `/api/v1/facade/state` and `/api/v1/facade/rollout`; they are not part of the backend contract.
- Fixtures shared by all backends live in [`contract/fixtures/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/contract/fixtures): serving snapshots and merge test vectors ([`merge/vectors.json`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/contract/fixtures/merge/vectors.json)).

### Contract-first workflow (design)

Change `openapi.yaml` in a PR, lint with Spectral, check for breaking changes with oasdiff, regenerate types, and require all three backends' contract suites to pass. The design's contract suites are Schemathesis property tests, a golden-response suite over `contract/fixtures`, and a cross-backend diff test.

**In PR #1:** [`scripts/contract-test.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/scripts/contract-test.py) checks that the spec lists the required paths and the fixture is non-empty, and (when `FACADE_URL` is set) makes one live `/api/v1/status` call through the facade. Schemathesis, golden responses, and the cross-backend diff are planned.

## Runtime contract (every image)

From Architecture v2 section 15.2 and the code:

- Listen on `$PORT` (all three images default to 8080).
- Configuration only from environment variables (`APP_BACKEND`, `APP_LANG`, `APP_RUNTIME`, `APP_COLOR`, `APP_VERSION`, `DATA_VERSION`, `AUTH_MODE`, `FACADE_KEY`, store endpoints).
- `/healthz`, `/readyz`, `/version`.
- Identity response headers on every response: `x-backend-env`, `x-backend-lang`, `x-backend-runtime`, `x-app-color`, `x-app-version`, `x-data-version`.
- Run as non-root (each Dockerfile sets a non-root user).
- Design items not yet in code: OTLP export to `$OTEL_EXPORTER_OTLP_ENDPOINT`, `server-timing` header, graceful shutdown within 10 s.

## The three backends

| | Go (`gcp-go`) | Python (`aws-python`) | .NET (`azure-dotnet`) |
| --- | --- | --- | --- |
| Code | [`backends/go-gcp`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/backends/go-gcp) | [`backends/python-aws`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/backends/python-aws) | [`backends/dotnet-azure`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure) |
| Framework | `net/http` ([`internal/api/server.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/go-gcp/internal/api/server.go)) | FastAPI + uvicorn ([`src/dashboard_api/main.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/python-aws/src/dashboard_api/main.py)) | ASP.NET Core minimal APIs ([`Program.cs`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure/Program.cs)) |
| Cloud runtime | Cloud Run | ECS on Fargate (arm64) | App Service for Linux |
| Object store client | GCS JSON API ([`internal/store/store.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/go-gcp/internal/store/store.go)) | boto3 S3 ([`store.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/python-aws/src/dashboard_api/store.py)) | Azure.Storage.Blobs ([`Store.cs`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure/Store.cs)) |
| KV in design | Firestore | DynamoDB | Cosmos DB for NoSQL |
| KV in PR #1 | Not wired; prefs in `prefs/<sub>.json` in GCS | DynamoDB `hcd-prefs` when its endpoint is configured, and always mirrored to `prefs/<sub>.json` in S3 | Not wired; prefs in `prefs/<sub>.json` in Blob |
| Merge implementation | Shared Go library [`libs/merge`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/libs/merge) | [`merge.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/python-aws/src/dashboard_api/merge.py) | [`Merge.cs`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure/Merge.cs) |
| Image | Multi-stage to `distroless/static-debian12:nonroot` ([`Dockerfile`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/go-gcp/Dockerfile)) | `python:3.12-slim` ([`Dockerfile`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/python-aws/Dockerfile)) | JIT `aspnet:10.0` ([`Dockerfile`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure/Dockerfile)); Native AOT sketch for the cloud in [`Dockerfile.aot`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure/Dockerfile.aot) |
| Tests | [`server_test.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/go-gcp/internal/api/server_test.go) | [`tests/test_api.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/python-aws/tests/test_api.py) | [`tests/DashboardApi.Tests`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure/tests/DashboardApi.Tests) (uses the merge vectors) |

All three seed an in-memory copy of the serving fixtures at startup (`FIXTURES_DIR`), so they can answer with no store configured. When a store endpoint is set, Go and Python read serving objects from that store; .NET falls back to memory for objects missing from Blob.

## Native services each backend uses (design, section 15.3)

| Concern | Go on Google Cloud | Python on AWS | .NET on Azure |
| --- | --- | --- | --- |
| Compute | Cloud Run | ECS on Fargate + cloudflared sidecar (Lambda is the cheaper alternative) | App Service for Linux, custom container, F1 then B1 |
| Registry | Artifact Registry or public GHCR | ECR (or public GHCR) | GHCR or ACR |
| Snapshots | Cloud Storage | S3 | Blob Storage |
| Small mutable state | Firestore (Native mode) | DynamoDB | Cosmos DB for NoSQL, free-tier account |
| Secrets | Secret Manager | Secrets Manager or SSM Parameter Store | Key Vault |
| Service identity | Runtime service account | ECS task role + execution role | User-assigned managed identity |
| CI identity | Workload Identity Federation | IAM OIDC provider + role | Entra app + federated credential |
