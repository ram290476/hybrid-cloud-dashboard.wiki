# Running Locally

There are two ways to run the whole system on the Mac. Both use the same code and the same facade; they differ in where the backends run and whether emulators are involved.

| | Mode A: `make demo` | Mode B: kind + Tilt |
| --- | --- | --- |
| Runs as | Four local processes | Containers in the kind cluster `hcd` |
| Stores | In-memory fixtures only (no emulators) | The six emulators in namespace `hcd-deps` |
| Needs | Go, Python venv with deps, .NET 10 SDK (optional) | OrbStack, kind, kubectl, helm, tilt (+ Python for seeding) |
| Start time | Seconds | Minutes (image builds, emulator pulls) |
| Good for | UI work, facade policy experiments, quick checks | Emulator code paths, blue/green, sync, outage drills |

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

### 0. Prerequisites

```bash
open -a OrbStack
docker context show        # orbstack
```

### 1. Create the cluster (`make cluster-up`)

```bash
make cluster-up
```

This runs, in order ([`Makefile`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/Makefile)):

1. `kind create cluster --name hcd --config deploy/local/kind-config.yaml` (host ports 80 and 443 mapped to the node).
2. Starts or creates the registry container `kind-registry` (`registry:2`, host port **5001** → 5000) and connects it to the `kind` network.
3. `helm install eg oci://docker.io/envoyproxy/gateway-helm -n envoy-gateway-system --create-namespace` (Envoy Gateway).
4. `kubectl apply -k deploy/overlays/local`: namespaces `hcd-deps` (emulators), `hcd` (apps), `observability` (OTel Collector + Grafana LGTM).

At this point the app pods in `hcd` show `ErrImagePull`/`ImagePullBackOff`. That is expected: their images (`localhost:5001/hcd-*:dev`) do not exist until Tilt builds them in step 4.

```bash
kubectl config current-context            # kind-hcd
kubectl -n hcd-deps get pods              # seaweedfs, fake-gcs, azurite, dynamodb, firestore, cosmos
kubectl -n envoy-gateway-system get pods
curl -s localhost:5001/v2/_catalog
```

The emulators pull large images on first run (Cosmos and the gcloud emulators image especially). Wait for `kubectl -n hcd-deps get pods` to show them Running.

### 2. Port-forward the emulators to the Mac

```bash
make pf-emulators
```

This starts six background port-forwards:

| Local port | Service in `hcd-deps` |
| --- | --- |
| 9000 | `minio` (SeaweedFS S3) |
| 4443 | `fake-gcs` |
| 10000 | `azurite` |
| 8000 | `dynamodb` |
| 8080 | `firestore` |
| 8081, 8082, 1234 | `cosmos` (gateway, health, Data Explorer) |

**Port clash:** the Firestore forward takes local port 8080, which Tilt also wants for the facade. Neither backend uses Firestore yet, so stop that one forward before `tilt up`:

```bash
pkill -f "port-forward svc/firestore"
```

(Forward it later on another port if you want to look at it: `kubectl -n hcd-deps port-forward svc/firestore 8085:8080 &`.)

### 3. Seed the emulators (`make local-seed`)

`local-seed` uses boto3, which needs credentials and a region even for emulators. [`scripts/hcd-sync-env.sh`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/scripts/hcd-sync-env.sh) exports the local endpoints and the SeaweedFS keys:

```bash
source backends/python-aws/.venv/bin/activate
. scripts/hcd-sync-env.sh
export AWS_DEFAULT_REGION=us-east-1
make local-seed
```

Expected output: `seeded fake-gcs` and `seeded seaweedfs and dynamodb`. It creates bucket `hcd-serving` in fake-gcs and SeaweedFS, uploads every JSON file under `contract/fixtures` with its relative path as the key (`serving/dashboard.json`, ...), and creates DynamoDB table `hcd-prefs`. It is safe to re-run, and **must** be re-run after an emulator pod restarts (all of them keep data in memory or in the container filesystem). Azurite is not seeded; the .NET backend creates its container on `/readyz` and serves snapshots from memory.

Seed before the backends start, or at least before you expect them Ready: the Go and Python pods fail `/readyz` until their bucket (and for Python, the table) exists.

### 4. Build and run the apps (`tilt up`)

```bash
tilt up
```

Press space for the Tilt UI. Tilt builds `localhost:5001/hcd-{go-gcp,python-aws,dotnet-azure,facade,frontend}`, pushes them to the local registry, applies `deploy/overlays/local`, rebuilds on file changes, and port-forwards:

| Local port | Target |
| --- | --- |
| 8080 | `facade` (namespace `hcd`) |
| 3000 | `lgtm` Grafana (namespace `observability`) |

What runs in `hcd`: `go-gcp-blue`, `python-aws-blue`, `dotnet-azure-blue` (1 replica each), their `-green` twins (0 replicas), `facade`, `frontend`; Services `go-gcp`, `python-aws`, `dotnet-azure` (blue), `*-preview` (green), `facade`, `frontend`; Gateway `hcd` with an HTTPRoute sending `/api` to the facade and `/` to the frontend.

### 5. Check health

```bash
kubectl -n hcd get pods
curl -s localhost:8080/healthz
curl -s localhost:8080/api/v1/facade/state | jq '.backends[] | {name, healthy, weight, color}'
for i in 1 2 3 4 5; do curl -s -D - -o /dev/null localhost:8080/api/v1/status | grep -i '^x-backend-env'; done
FACADE_URL=http://localhost:8080 make contract-test      # "live status via go|python|dotnet"
```

The in-cluster facade also injects dev tokens (`DEV_INJECT_TOKEN=1` in [`deploy/base/facade/deployment.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/deploy/base/facade/deployment.yaml)) and uses [`routing-policy.kind.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/policy/routing-policy.kind.yaml) mounted from a ConfigMap.

**The UI in kind:** the in-cluster facade has no `FRONTEND_DIR`, so http://localhost:8080/hybrid.html is not served there. The intended path is the Envoy Gateway (`/` → frontend, `/api` → facade). That path is **not verified**: the repo does not create the `GatewayClass` named `eg` that `gateway.yaml` references, and the kind port mapping (host 80 → node 80) does not by itself reach Envoy's Service. See [[Troubleshooting]] for the fix to try. For UI work, Mode A is the reliable option.

### 6. Tear down

```bash
tilt down                                         # removes what Tilt applied
pkill -f "kubectl -n hcd-deps port-forward"       # stop the emulator forwards
kind delete cluster --name hcd                    # delete the cluster
docker rm -f kind-registry                        # optional: also remove the registry (and its images)
```

There is no `make cluster-down` target yet (**planned**). To pause instead of deleting, quit OrbStack; the kind node container restarts with it, but emulator data is lost, so re-run `make local-seed`.

## Resource tips (24 GB Mac, ~12 GB for OrbStack)

- **Heaviest pods:** the Cosmos DB emulator (requests 1 Gi, limit 3 Gi), Grafana LGTM (512 Mi / 2 Gi), and the Firestore emulator (a JVM). Neither Cosmos nor Firestore is used by the code yet, so they are the first to drop:
  ```bash
  kubectl -n hcd-deps scale deploy/cosmos deploy/firestore --replicas=0
  ```
  Tilt re-applies the overlay when manifests change, which resets replicas. To drop them permanently on your machine, remove `firestore.yaml` and `cosmos.yaml` from [`deploy/overlays/local/deps/kustomization.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/deploy/overlays/local/deps/kustomization.yaml) locally (do not commit). The APIs still work: they serve fixtures from memory.
- Watch usage with `docker stats` or OrbStack's dashboard; raise OrbStack's memory in its Settings if pods are OOMKilled.
- Do not run Mode A and Mode B at the same time: both want port 8080, and Mode A's backends use 8081-8083, which clash with the Cosmos forwards.
