# Running Locally

There are two ways to run the whole system on the Mac. Both use the same code and the same facade; they differ in where the backends run and whether emulators are involved.

| | Mode A: `make demo` | Mode B: kind + Tilt |
| --- | --- | --- |
| Runs as | Four local processes | Containers in the kind cluster `hcd` |
| Stores | In-memory fixtures only (no emulators) | The six emulators in namespace `hcd-deps` (SeaweedFS replaces MinIO) |
| Needs | Go, Python venv with deps, .NET 10 SDK (optional) | OrbStack, kind, kubectl, helm, tilt (+ Python for seeding) |
| Open | http://127.0.0.1:8080/ and `/hybrid.html` | http://127.0.0.1/ and `/hybrid.html` (Envoy Gateway on host 80). `make pf-gateway` on 8088 is the fallback if that mapping is missing or port 80 is taken |
| Start time | Seconds | Minutes (image builds, emulator pulls) |
| Good for | UI work, facade policy experiments, quick checks | Emulator code paths, blue/green, sync, outage drills |

The full host, in-cluster, and dependency port list, including the Mac reservation of **8080** for the Tilt facade forward and **8081** for job-search-local, is on [[Local Ports]].

## Mode A: process stack (`make demo`)

[`scripts/demo.sh`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/scripts/demo.sh) starts:

| Process | Port | Env set by the script | Log |
| --- | --- | --- | --- |
| Go backend (`gcp-go`) | 8081 | `APP_COLOR=blue`, `FIXTURES_DIR` | `/tmp/hcd-demo/go.log` |
| Python backend (`aws-python`) via uvicorn | 8082 | same | `/tmp/hcd-demo/python.log` |
| .NET backend (`azure-dotnet`), only if `dotnet` is found | 8083 | `FIXTURES_DIR`, `ASPNETCORE_URLS` | `/tmp/hcd-demo/dotnet.log` |
| Facade | 8080 | `FRONTEND_DIR=frontend`, `DEV_INJECT_TOKEN=1`, `ROUTING_POLICY=facade/policy/routing-policy.local.yaml` | `/tmp/hcd-demo/facade.log` (includes one JSON audit line per request) |

All processes get `AUTH_MODE=dev` and `DEV_JWT_SECRET` (default `local-dev-secret-change-me`).

### Start

```bash
cd ~/src/hybrid-cloud-dashboard
source backends/python-aws/.venv/bin/activate   # venv with fastapi uvicorn boto3 pytest httpx (see Local Tools)
make demo
```

The script prints `demo listening on http://127.0.0.1:8080/hybrid.html`.

- Operations page: http://127.0.0.1:8080/hybrid.html (backend cards, route table, last audit rows; refreshes every 2 s).
- Market UI: http://127.0.0.1:8080/ (the copied investor-dashboard app, served by the facade).

The facade starts every backend as unhealthy and marks it healthy after two successful `/healthz` probes (5 s apart), so allow about 10-15 s before all cards turn green.

### Check health

```bash
curl -s localhost:8081/healthz; echo     # {"backend":"gcp-go","color":"blue",...}
curl -s localhost:8082/healthz; echo     # aws-python
curl -s localhost:8083/healthz; echo     # azure-dotnet
curl -s localhost:8080/healthz           # {"role":"facade","status":"ok"}
curl -s localhost:8080/api/v1/facade/state | jq '.backends[] | {name, healthy, weight}'
curl -s -D - -o /dev/null localhost:8080/api/v1/status | grep -i '^x-backend'
```

The facade injects a dev JWT, so `/api/...` calls through port 8080 need no token. Direct backend calls on 8081-8083 do (see [[Testing Scenarios]]).

### Stop

Press Ctrl-C in the terminal running `make demo` (the script kills its children on exit). If a port is still held afterwards, `go run` may have left its compiled binary running:

```bash
lsof -nP -iTCP:8080-8083 -sTCP:LISTEN
lsof -tiTCP:8080-8083 -sTCP:LISTEN | xargs kill
```

## Mode B: kind cluster + Tilt

Current flow as of integration branch `cursor/hybrid-cloud-v2-4a4d` @ `e37e494` (21 Oct 2026). Order matters: **seed only after Tilt has created the emulator pods**.

### 0. Prerequisites

```bash
open -a OrbStack
docker context show        # orbstack
cd ~/src/hybrid-cloud-dashboard
source backends/python-aws/.venv/bin/activate   # Python 3.13 venv (see [[Local Tools]]); make local-seed needs boto3
```

### 1. Create the cluster (`make cluster-up`)

```bash
make cluster-up
```

Safe to re-run (PR #8). In order ([`Makefile`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/Makefile)):

1. Starts or creates the registry container `kind-registry` (`registry:2`, `127.0.0.1:5001` → 5000).
2. Creates kind cluster `hcd` from [`deploy/local/kind-config.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/deploy/local/kind-config.yaml) **only if it does not exist** (otherwise prints `kind cluster hcd already exists; leaving it in place`). The config maps node port **30080** (Envoy) to Mac port **80**, and 443 to 443.
3. Connects the registry to the `kind` network and writes the containerd mirror for `localhost:5001` on each node.
4. `helm upgrade --install eg oci://docker.io/envoyproxy/gateway-helm -n envoy-gateway-system --create-namespace`.
5. `kubectl apply -k deploy/overlays/local`: namespaces `hcd-deps` (emulators), `hcd` (apps, Gateway), `observability` (OTel Collector + Grafana LGTM), plus the `GatewayClass` `eg` (PR #7) and an `EnvoyProxy` that makes the Envoy Service a NodePort on 30080 (PR #39).

App pods in `hcd` show `ImagePullBackOff` until Tilt builds the images. That is expected.

### 2. Start Tilt

```bash
tilt up            # Tilt UI: http://localhost:10350
```

The [`Tiltfile`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/Tiltfile) builds five images (`localhost:5001/hcd-go-gcp`, `hcd-python-aws`, `hcd-dotnet-azure`, `hcd-facade`, `hcd-frontend`) with a narrow build context (`only=` plus [`.dockerignore`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/.dockerignore), PR #13), applies `deploy/overlays/local`, and:

| Tilt resource | What it is | Port-forward |
| --- | --- | --- |
| `frontend` | nginx serving the market UI and `/config.json` | (via Gateway) |
| `facade` | Go policy engine, also serves `frontend/` (`FRONTEND_DIR=/frontend`) | `localhost:8080` |
| `go-gcp-blue`, `python-aws-blue`, `dotnet-azure-blue` | The three APIs | none |
| `go-gcp-green`, `python-aws-green`, `dotnet-azure-green` | 0 replicas, `pod_readiness="ignore"` so `tilt ci` can finish | none |
| `lgtm` | Grafana LGTM | `localhost:3000` (Grafana) |
| `hcd-sync` | local resource: one `hcd-sync -once` pass after sourcing `scripts/hcd-sync-env.sh` | none |

Wait until the `hcd-deps` emulators and the three blue APIs are green in the Tilt UI. The Go and Python `/readyz` probes now create their GCS/S3 bucket and the DynamoDB `hcd-prefs` table when missing (PR #44), like the .NET probe does for its blob container, so the APIs become Ready on a fresh emulator even before seeding.

### 3. Port-forward the emulators and the Gateway

```bash
make pf-emulators     # six background kubectl port-forwards (table below)
make pf-gateway       # foreground: Envoy Service in envoy-gateway-system -> http://127.0.0.1:8088
```

| Mac port | Service in `hcd-deps` |
| --- | --- |
| 9000 | `minio` (alias Service of SeaweedFS S3) |
| 4443 | `fake-gcs` |
| 10000 | `azurite` |
| 8000 | `dynamodb` |
| 8787 | `firestore` (container port 8080) |
| 18081 / 18080 / 11234 | `cosmos` gateway / health / Data Explorer (8081 / 8080 / 1234) |

These ports stay off the process-mode ports 8080-8083 (PR #6). `make pf-gateway` looks up the Envoy Service by label `gateway.envoyproxy.io/owning-gateway-name=hcd` in namespace **`envoy-gateway-system`** (PR #43; Envoy Gateway creates it there, not in `hcd`).

Because `make pf-gateway` holds the terminal and the forwards die with a closed terminal, a convenient pattern is to keep them in detached `screen` sessions (plain `screen`, not part of the repo):

```bash
screen -dmS hcd-pf-gateway make pf-gateway
screen -ls                       # list sessions
screen -r hcd-pf-gateway         # attach (Ctrl-a d to detach)
screen -S hcd-pf-gateway -X quit # stop
```

With a cluster created after PR #39, `http://127.0.0.1/` (port 80) also reaches the Gateway without any forward. A cluster created before that does not get the port mapping until `make cluster-down && make cluster-up`; use `make pf-gateway` (8088) until then, or if port 80 is taken.

### 4. Seed the emulators (after Tilt)

```bash
make local-seed
```

[`scripts/local-seed.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/scripts/local-seed.py) sets dummy AWS credentials and region itself (PR #14, no `hcd-sync-env.sh` needed) and seeds **fake-gcs, SeaweedFS, DynamoDB, and Azurite** (Azurite Shared Key signing fixed in PRs #38 and #45). Expect `seeded fake-gcs`, `seeded seaweedfs and dynamodb`, `seeded azurite`. A `... skipped: <error>` line names the emulator that failed.

`tilt up` re-applies the manifests and can recreate the `hcd-deps` pods, and old port-forwards then stop working (PR #44). SeaweedFS, DynamoDB, Firestore, and Cosmos still keep data in memory or an emptyDir, so a seed that ran **before** Tilt (or before those pods rolled) is wiped on those stores. [PR #81](https://github.com/ram290476/hybrid-cloud-dashboard/pull/81) mounts fake-gcs and Azurite on the kind node, so a restart of those two pods keeps their files (deleting the cluster still wipes them). If Tilt later rolls the emulator pods, re-run the port forwards with kubectl context `kind-hcd` (see [[Local Ports]]), then `make local-seed`, and `make dash-import` again if you need the investor-dashboard snapshot (see [[Dash Import]]).

### 4b. Optional: import investor-dashboard serving data

After the emulators are seeded, `make dash-import` can copy live investor-dashboard `serving/` objects into `hcd-serving` on all three local stores. It only lists and gets objects on AWS; it never writes to AWS. Export `DASH_BUCKET`, `AWS_PROFILE`, and `AWS_REGION` first. Prefer a least-privilege read-only IAM profile limited to `serving/*` over the account root user. Use the project `.venv` if the default `python3` has no boto3. Full prerequisites, the `chart_data` → `chart` rename, verification, and troubleshooting are on [[Dash Import]] ([issue #82](https://github.com/ram290476/hybrid-cloud-dashboard/issues/82), feature [PR #81](https://github.com/ram290476/hybrid-cloud-dashboard/pull/81), docs [PR #83](https://github.com/ram290476/hybrid-cloud-dashboard/pull/83)).

```bash
export DASH_BUCKET=<investor-dashboard serving bucket>
export AWS_PROFILE=<read-only profile>
export AWS_REGION=<bucket region>
# pf-emulators must already be listening, with context kind-hcd
./.venv/bin/python scripts/dash-import.py
```


### 4c. Investor-dashboard collectors

`make collect-seed`, `make collect-sync-dry-run`, and `make collect NAME=daily-prices` talk to context `kind-hcd`. They use the image already on `cronjob/invdash-sync` (the Tilt tag after `tilt up`, or `localhost:5001/hcd-data-jobs:dev` after `make deploy`, which loads that tag with `kind load docker-image --name hcd`). A missing `NAME` prints a usage line and does not run `make test`. Fixed in [PR #103](https://github.com/ram290476/hybrid-cloud-dashboard/pull/103), squash-merged to `cursor/hybrid-cloud-v2-4a4d` as `a89a5e37330de76395147862bffea3eaa4322a17` ([issue #102](https://github.com/ram290476/hybrid-cloud-dashboard/issues/102)). The data-jobs image pin is investor-dashboard `bc235075f00691979e77e5c077d8a0d4be153e8f`, squash-merged in [PR #105](https://github.com/ram290476/hybrid-cloud-dashboard/pull/105) as `91702fbf6892c81973108383d2ee02654fd241d8` ([issue #104](https://github.com/ram290476/hybrid-cloud-dashboard/issues/104)).

### 5. Open the pages

| URL | Page |
| --- | --- |
| http://127.0.0.1/ | Market dashboard through Envoy Gateway (`/` → `frontend`, `/api`, `/healthz`, `/readyz`, `/version` → `facade`). Primary URL when the kind host-80 mapping is present |
| http://127.0.0.1/hybrid.html | Hybrid operations page (backend cards, routing, audit log, plus Data health, Logs, and Alerts tabs; see [[Operations Tabs]]) |
| http://127.0.0.1:8088/ and `/hybrid.html` | Same pages via `make pf-gateway` (fallback; see [[Local Ports]]) |
| http://127.0.0.1:8080/hybrid.html | Same page via Tilt's direct facade forward (skips the Gateway) |
| http://localhost:10350 | Tilt UI |
| http://localhost:3000 | Grafana (LGTM) |

The Operations, Data health, Logs, and Alerts tabs are described on [[Operations Tabs]].

The local overlay mounts [`config.local.json`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/deploy/overlays/local/app/config.local.json) as `/config.json` on the frontend and facade (PR #47): `apiBaseUrl` `/api/v1`, `authMode` `dev`, so the page skips Cognito and the facade injects the dev token (`DEV_INJECT_TOKEN=1`). The shared UI is synced from investor-dashboard `28afeec` (PR #75, merge `b7eeff2` on `cursor/hybrid-cloud-v2-4a4d`, issue #74). Earlier syncs: PR #50 → `9744d57`, PR #55 → `7b0b7f9`, PR #63 → `6cd5fa5`, PR #65 → `ef1b81f`, PR #69 → `f6c4c1e`, PR #71 → `9721ca3`, PR #73 → `f9805e4`.

![Operations page after the 28afeec sync](images/issue-74-operations.png)

Quick checks:

```bash
curl -s http://127.0.0.1:8088/healthz
curl -s http://127.0.0.1:8088/config.json
curl -s http://127.0.0.1:8080/api/v1/facade/state | jq '.backends[] | {name, healthy, weight}'
make contract-test
```

### 6. Rebuild after pulling fixes

```bash
git pull --ff-only
tilt trigger frontend          # or: facade, dotnet-azure-blue, python-aws-blue, go-gcp-blue
```

Tilt normally rebuilds on file change; `tilt trigger <resource>` forces the rebuild/redeploy of one resource (same as the refresh button in the Tilt UI). The facade build context includes `frontend/`, so UI changes served at `/hybrid.html` on 8080 need `tilt trigger facade` as well as `tilt trigger frontend`. Restarting the facade clears the routing audit log (open issue #52). If manifests under `deploy/` changed, Tilt re-applies them; re-run `make pf-emulators` and `make local-seed` if the emulator pods were recreated.

### 7. Tear down

```bash
tilt down                                         # removes what Tilt applied
pkill -f "kubectl -n hcd-deps port-forward"       # stop the emulator forwards
screen -S hcd-pf-gateway -X quit                  # if you started the gateway forward in screen
make cluster-down                                 # deletes kind cluster hcd and the kind-registry container
```

## Resource tips (24 GB Mac, ~12 GB for OrbStack)

- **Heaviest pods:** the Cosmos DB emulator (requests 1 Gi, limit 3 Gi), Grafana LGTM (512 Mi / 2 Gi), and the Firestore emulator (a JVM). Neither Cosmos nor Firestore is used by the code yet, so they are the first to drop:
  ```bash
  kubectl -n hcd-deps scale deploy/cosmos deploy/firestore --replicas=0
  ```
  Tilt re-applies the overlay when manifests change, which resets replicas. To drop them permanently on your machine, remove `firestore.yaml` and `cosmos.yaml` from [`deploy/overlays/local/deps/kustomization.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/deploy/overlays/local/deps/kustomization.yaml) locally (do not commit). The APIs still work: they serve fixtures from memory.
- SeaweedFS is capped (PR #37): `-master.volumeSizeLimitMB=64`, `-volume.max=8`, emptyDir `sizeLimit: 1Gi`, so it no longer fills the kind node disk.
- Watch usage with `docker stats` or OrbStack's dashboard; raise OrbStack's memory in its Settings if pods are OOMKilled.
- Do not run Mode A and Mode B at the same time: both want port 8080. (The emulator forwards no longer clash with 8081-8083.)
