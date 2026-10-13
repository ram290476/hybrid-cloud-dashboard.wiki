# Mock Cloud Environments

In kind, six emulators in namespace `hcd-deps` stand in for each cloud's object store and key-value table, so each backend uses its own cloud's API with only the endpoint changed and no cloud account, credentials, or cost. Manifests: [`deploy/overlays/local/deps/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/deploy/overlays/local/deps) (one Deployment + Service each, no Helm).

## Overview

| Cloud | Real service | Emulator (image) | Service:port in `hcd-deps` | Mac port (`make pf-emulators`) | Used by code? |
| --- | --- | --- | --- | --- | --- |
| AWS | S3 | **SeaweedFS** `chrislusf/seaweedfs:3.80` (`weed server -s3`) | `seaweedfs:9000` and `minio:9000` (same pods) | 9000 | Yes: `python-aws` snapshots + `prefs/<sub>.json`; hcd-sync |
| AWS | DynamoDB | **DynamoDB Local** `amazon/dynamodb-local:2.5.2` (`-sharedDb -inMemory`) | `dynamodb:8000` | 8000 | Yes: `python-aws` prefs table `hcd-prefs` |
| GCP | Cloud Storage | **fake-gcs-server** `fsouza/fake-gcs-server:1.52.2` (`-scheme http -port 4443 -backend memory`) | `fake-gcs:4443` | 4443 | Yes: `go-gcp` snapshots + prefs; hcd-sync |
| GCP | Firestore | **Firestore emulator** `gcr.io/google.com/cloudsdktool/google-cloud-cli:emulators` (project `hcd-local`) | `firestore:8080` | 8080 (clashes with Tilt; use 8085) | **No** (env var set, client not wired) |
| Azure | Blob Storage | **Azurite** `mcr.microsoft.com/azure-storage/azurite:3.33.0` (`azurite-blob --loose --skipApiVersionCheck`) | `azurite:10000` | 10000 | Yes: `dotnet-azure` snapshots + prefs; hcd-sync |
| Azure | Cosmos DB for NoSQL | **Cosmos DB emulator vNext** `mcr.microsoft.com/cosmosdb/linux/azure-cosmos-emulator:vnext` (`PROTOCOL=https`, `GATEWAY_PUBLIC_ENDPOINT=cosmos.hcd-deps`) | `cosmos:8081` gateway, `:8080` health, `:1234` Data Explorer | 8081, 8082 (health), 1234 | **No** |

**MinIO is not used.** The setup plan and architecture document name MinIO; it no longer publishes a prebuilt image, so the code uses SeaweedFS and also exposes it as a Service named `minio` on port 9000. Every `aws --endpoint-url http://localhost:9000` command and the `AWS_ENDPOINT_URL_S3=http://minio...` setting work unchanged. SeaweedFS credentials come from the `seaweedfs-s3` ConfigMap: access key `minioadmin`, secret `minioadmin`.

None of the emulators has a persistent volume. Data is lost when a pod restarts; re-run `make local-seed`.

## How each backend is pointed at its emulator

The switch is environment variables only. In kind they are set in each Deployment under [`deploy/base/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/deploy/base):

| Backend | Variables (kind values) | Code that reads them |
| --- | --- | --- |
| `go-gcp` | `STORAGE_EMULATOR_HOST=http://fake-gcs.hcd-deps.svc.cluster.local:4443`, `GCS_BUCKET=hcd-serving`, `FIRESTORE_EMULATOR_HOST=firestore.hcd-deps.svc.cluster.local:8080` (read but unused) | [`cmd/api/main.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/go-gcp/cmd/api/main.go) |
| `python-aws` | `AWS_ENDPOINT_URL_S3=http://minio.hcd-deps.svc.cluster.local:9000`, `AWS_ENDPOINT_URL_DYNAMODB=http://dynamodb.hcd-deps.svc.cluster.local:8000`, `AWS_ACCESS_KEY_ID=minioadmin`, `AWS_SECRET_ACCESS_KEY=minioadmin`, `AWS_DEFAULT_REGION=us-east-1`, `S3_BUCKET=hcd-serving`, `PREFS_TABLE=hcd-prefs` | [`store.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/python-aws/src/dashboard_api/store.py) |
| `dotnet-azure` | `AZURE_STORAGE_CONNECTION=DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=<Azurite well-known key>;BlobEndpoint=http://azurite.hcd-deps.svc.cluster.local:10000/devstoreaccount1;`, `BLOB_CONTAINER=hcd-serving` | [`Program.cs`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure/Program.cs), [`Store.cs`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure/Store.cs) |

The setup plan's names `Storage__ConnectionString`, `Cosmos__Endpoint`, `Cosmos__Key`, and `GOOGLE_CLOUD_PROJECT` are **not** what the code reads; use the names above.

**With no endpoint variable set** (process mode, or a cloud deploy today) each backend uses in-memory fixtures. Real-cloud clients with workload identity are **planned**.

### Process-mode backend against the port-forwarded emulators

The same variables work for a backend you run on the Mac (Mode B cluster up, `make pf-emulators`, `make local-seed` done):

```bash
# Go
cd backends/go-gcp
PORT=8091 FIXTURES_DIR=$PWD/../../contract/fixtures STORAGE_EMULATOR_HOST=http://127.0.0.1:4443 GCS_BUCKET=hcd-serving go run ./cmd/api

# Python
PORT=8092 AWS_ENDPOINT_URL_S3=http://127.0.0.1:9000 AWS_ENDPOINT_URL_DYNAMODB=http://127.0.0.1:8000 \
  AWS_ACCESS_KEY_ID=minioadmin AWS_SECRET_ACCESS_KEY=minioadmin AWS_DEFAULT_REGION=us-east-1 \
  python3 -m uvicorn dashboard_api.main:app --app-dir backends/python-aws/src --port 8092

# .NET
cd backends/dotnet-azure
ASPNETCORE_URLS=http://127.0.0.1:8093 \
AZURE_STORAGE_CONNECTION='DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=http://127.0.0.1:10000/devstoreaccount1;' \
  dotnet run --no-launch-profile
```

(The ports 8091-8093 avoid the 8080-8082 forwards. The Azurite key is Microsoft's public well-known development key, not a secret.)

## Seed data

`make local-seed` ([`scripts/local-seed.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/scripts/local-seed.py)) creates bucket `hcd-serving` in fake-gcs and SeaweedFS, uploads every `*.json` under [`contract/fixtures`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/contract/fixtures) keyed by relative path, and creates DynamoDB table `hcd-prefs` (hash key `user_sub`, on-demand). Seeded keys:

- `serving/dashboard.json`, `serving/status.json`, `serving/chart/TSLA.json`, `serving/chart/SPCX.json`
- `merge/vectors.json` (uploaded too because it is under fixtures; unused by the APIs)

The .NET backend does not need Azurite seeded: when a blob is missing it falls back to the fixtures bundled from `FIXTURES_DIR` (default: the nearest `contract/fixtures`).

Overridable with `GCS_EMULATOR_HOST`, `GCS_BUCKET`, `S3_ENDPOINT`, `S3_BUCKET`, `DYNAMODB_ENDPOINT`; it needs AWS credentials and a region in the shell (`. scripts/hcd-sync-env.sh; export AWS_DEFAULT_REGION=us-east-1`). Azurite is not seeded.

Preferences have no seed: the first `GET /api/v1/prefs` for a user creates a default document (theme `industrial-dark`, time zone `America/New_York`, palette `green-red`, period `1M`, tickers and pins `TSLA`, `SPCX`). Each backend stores it as `prefs/<sub>.json` in its object store.

## Inspecting data from the Mac

Requires `make pf-emulators` running.

### SeaweedFS (S3) and DynamoDB Local

```bash
export AWS_ACCESS_KEY_ID=minioadmin AWS_SECRET_ACCESS_KEY=minioadmin AWS_DEFAULT_REGION=us-east-1
aws --endpoint-url http://localhost:9000 s3 ls
aws --endpoint-url http://localhost:9000 s3 ls s3://hcd-serving --recursive
aws --endpoint-url http://localhost:9000 s3 cp s3://hcd-serving/prefs/user-1.json -
aws --endpoint-url http://localhost:8000 dynamodb list-tables
aws --endpoint-url http://localhost:8000 dynamodb scan --table-name hcd-prefs
```

### fake-gcs-server (GCS JSON API)

```bash
curl -s http://localhost:4443/storage/v1/b | jq '.items[].name'
curl -s "http://localhost:4443/storage/v1/b/hcd-serving/o?prefix=prefs/" | jq '.items[].name'
curl -s "http://localhost:4443/storage/v1/b/hcd-serving/o/prefs%2Fuser-1.json?alt=media" | jq .
```

`curl` is the reliable client here; pointing `gcloud storage` at fake-gcs was not verified.

### Azurite (Blob)

`UseDevelopmentStorage=true` targets `http://127.0.0.1:10000/devstoreaccount1`, which is where the port-forward listens:

```bash
az storage container list --connection-string "UseDevelopmentStorage=true" -o table
az storage blob list --container-name hcd-serving --connection-string "UseDevelopmentStorage=true" -o table
az storage blob download --container-name hcd-serving --name prefs/user-1.json --file /dev/stdout --connection-string "UseDevelopmentStorage=true"
```

The container `hcd-serving` appears after the .NET backend's first `/readyz` or prefs write (not `serving`/`reference` as the setup plan says).

### Firestore and Cosmos DB emulators

Not used by the code. To look at them: `kubectl -n hcd-deps port-forward svc/firestore 8085:8080` then `curl -s localhost:8085/`; Cosmos Data Explorer at http://localhost:1234 and health on local port 8082 (via `make pf-emulators`). The exact Cosmos health path and Data Explorer contents were not verified.

## What is stubbed locally

| Real thing | Local stand-in | Notes |
| --- | --- | --- |
| Cognito sign-in + JWKS validation | Dev HMAC JWT: `DEV_JWT_SECRET=local-dev-secret-change-me`, issuer `http://localhost/dev-auth`, audience `hcd-local` | `python3 scripts/dev_token.py` mints one for `sub=user-1` (expires 2027-01-15). The facade with `DEV_INJECT_TOKEN=1` mints one for `sub=local-user` when a request has no token. `AUTH_MODE=cognito` returns 401 |
| Firestore (Go prefs) | `prefs/<sub>.json` in fake-gcs | Firestore client not wired |
| Cosmos DB (.NET prefs) | `prefs/<sub>.json` in Azurite | Cosmos client not wired |
| DynamoDB (Python prefs) | DynamoDB Local **and** `prefs/<sub>.json` in SeaweedFS | Python reads DynamoDB first; hcd-sync only touches the S3 copy |
| OpenTelemetry export | Collector (`otel-collector` 4317/4318) and Grafana LGTM in `observability` | SDKs not linked; only the facade's stdout audit and the identity headers exist |
| Cloud facade (k3s + Cloudflare Tunnel) | Same Go facade binary in kind or as a process | |
| `x-facade-key` | Not set locally (`FACADE_KEY` empty), so backends accept direct calls | Set `FACADE_KEY` on backends and facade to test the 403 path |
