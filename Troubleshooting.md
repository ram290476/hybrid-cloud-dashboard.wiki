# Troubleshooting

Problems you are likely to hit with [[Running Locally]], [[Mock Cloud Environments]], and [[Testing Scenarios]], and what to do. Each fix uses only commands and names that exist in the repo, unless marked otherwise.

## Cluster and images

**`make cluster-up` fails with "Cannot connect to the Docker daemon".** OrbStack is not running. Start it (`open -a OrbStack`) and check with `docker info`.

**`docker run ... -p 5001:5000 registry:2` fails: port is already allocated.** Something else holds 5001 (`lsof -nP -iTCP:5001 -sTCP:LISTEN`). If it is an old `kind-registry` container, `docker start kind-registry`; otherwise stop the other process. Tilt pushes to `localhost:5001/hcd-*`, so the port is fixed.

**`kubectl` talks to the wrong cluster.** The cluster is named `hcd`, so the context is `kind-hcd`: `kubectl config use-context kind-hcd`. Tilt uses the current context.

**Pods in `hcd` show `ImagePullBackOff` right after `make cluster-up`.** Expected: `cluster-up` applies the manifests before any image exists. Run `tilt up`; it builds and pushes the images and the pods recover.

**The Gateway never becomes `Programmed`.** [`deploy/overlays/local/app/gateway.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/deploy/overlays/local/app/gateway.yaml) uses `gatewayClassName: eg`, and the repo does not create that GatewayClass (`cluster-up` only installs the Envoy Gateway Helm chart). Envoy Gateway's quick-start creates it like this (from the Envoy Gateway docs, not the repo):

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
```

You do not need the Gateway for any scenario on these pages: Tilt forwards the facade to `localhost:8080` for the API. The in-cluster facade has no `FRONTEND_DIR`, so for the UI use `make demo` (see [[Running Locally]]).

**`kubectl get pods -A` is slow or pods are `OOMKilled` / `Pending`.** The emulators are heavy, Cosmos DB vNext in particular. Raise OrbStack's memory limit (Settings → System), or scale down what you do not use:

```bash
kubectl -n hcd-deps scale deploy/cosmos deploy/firestore --replicas=0
kubectl -n observability scale deploy --all --replicas=0
```

Neither Cosmos nor Firestore is used by the code today (see [[Mock Cloud Environments]]).

**An emulator pod crash-loops with `exec format error`.** The image has no arm64 build and the node cannot run amd64. Check with `docker manifest inspect <image> | grep architecture`. Pinned images were not checked for arm64 one by one; the `google-cloud-cli:emulators` image is the most likely candidate. OrbStack can run amd64 images through Rosetta.

## Ports

**`port-forward` fails: `unable to listen on port 8080`.** `make pf-emulators` forwards Firestore to 8080, which Tilt also uses for the facade, and it forwards Cosmos to 8081/8082, which `make demo` uses. Run one of them, or stop the conflicting forward:

```bash
pkill -f "port-forward svc/firestore"
lsof -nP -iTCP:8080 -sTCP:LISTEN          # see who owns the port
```

**`make demo` reports `address already in use` on 8080-8083.** A previous run left something behind. Stopping `go run` does not always stop the compiled program it started, so the old backend keeps the port:

```bash
for p in 8080 8081 8082 8083; do lsof -tiTCP:$p -sTCP:LISTEN | xargs -r kill; done
```

**`port-forward` processes left behind** after closing a terminal: `pkill -f "kubectl -n hcd-deps port-forward"` (emulators) and `pkill -f "kubectl -n hcd port-forward"` (backends).

## Backends

**A backend pod is `Running` but not `Ready` in kind.** Its `/readyz` checks its store. Most often: the emulator is not up yet, or `make local-seed` has not run (Go and Python return 503 when the `hcd-serving` bucket, or Python's `hcd-prefs` table, is missing). Check:

```bash
kubectl -n hcd describe pod -l app=python-aws | sed -n '/Events/,$p'
kubectl -n hcd logs deploy/python-aws-blue
kubectl -n hcd-deps get pods
```

**`make local-seed` fails with `NoCredentialsError` or `NoRegionError`.** It uses boto3 and reads credentials from the shell. Run `. scripts/hcd-sync-env.sh; export AWS_DEFAULT_REGION=us-east-1` first.

**Snapshots return 404 after an emulator restart.** The emulators keep data in memory only. Run `make local-seed` again.

**Go backend returns 404 for `/api/v1/dashboard` when started from VS Code or from `cmd/api`.** It looks for `contract/fixtures` relative to its working directory. Set `FIXTURES_DIR` to the absolute path of `contract/fixtures` (the "Go API" launch configuration does not set it).

**Every API call answers 401.** No bearer token. Through the facade, `DEV_INJECT_TOKEN=1` adds one (set by `make demo` and in kind). Directly against a backend, pass `-H "Authorization: Bearer $(make -s dev-token)"`. Use `make -s`: plain `make dev-token` also prints the command, which breaks `$(...)`. A backend with `AUTH_MODE` other than `dev` rejects everything; Cognito validation is planned.

**403 `missing facade key`.** `FACADE_KEY` is set on the backend. Unset it or send `x-facade-key` with the same value.

**`PUT /api/v1/prefs` returns 409 `version conflict`.** You sent a stale `version`. `GET` first and send back the `version` you received.

**The Python backend shows old preferences after `make sync-status`.** It reads DynamoDB before S3, and hcd-sync only updates the S3 object. Check `s3://hcd-serving/prefs/<sub>.json` instead (see [[Testing Scenarios]]).

## Facade and routing

**`/api/v1/facade/state` shows every backend `healthy: false` right after start.** Backends start unhealthy and need two good probes (probe interval 5 s). Wait about 10 seconds.

**Requests get `502 no healthy backend`.** All backends failed three probes in a row. Check each one's `/healthz` directly, and the endpoints in the policy file (`routing-policy.local.yaml` uses `127.0.0.1:8081-8083`; `routing-policy.kind.yaml` uses the cluster Services).

**A policy edit has no effect.** The facade reads the policy only at startup. Restart it (process mode), or after Tilt applies the new ConfigMap run `kubectl -n hcd rollout restart deploy/facade`. Weights also hold for `min_dwell_s` (120 s) and ignore changes under `hysteresis_pct` (10%).

**Prefs requests are not sticky to one backend.** The policy says `hash_on: jwt-sub` but the code checks `jwt_sub`, so affinity is off. Changing the YAML to `jwt_sub` turns it on (not tested here).

**Manual `kubectl scale` or `patch` changes revert.** Tilt re-applies the manifests on each change it sees. Do blue/green and outage tests with Tilt idle, or run `tilt down` and apply the overlay with `kubectl apply -k deploy/overlays/local`.

## Sync

**`make sync-status` prints `wrote 0` and nothing changes.** It reads its stores from environment variables only; with none set it syncs nothing. Run `. scripts/hcd-sync-env.sh` in the same shell first, and make sure `make pf-emulators` is running (it talks to `127.0.0.1:4443`, `:9000`, `:10000`).

**The launchd agent does nothing.** It expects the repo at `~/src/hybrid-cloud-dashboard`, needs `go` on the `PATH` launchd gives it, and logs to `/tmp/hcd-sync.log`. Check `launchctl list | grep hcd-sync` and the log.

**A preference change is ignored by the merge.** Clock stamps more than 5 minutes in the future are rejected; lists are capped at 25 tickers and 6 pins.

## Builds and tests

**`make test-dotnet` fails with `dotnet: command not found`.** The Makefile uses `$(DOTNET)`; install the .NET 8 SDK or pass the path: `make test-dotnet DOTNET=$HOME/.dotnet/dotnet`.

**`make terraform-validate` fails offline.** `terraform init` downloads providers for each of the 8 roots. Needs network; log in `/tmp/hcd-tf-init.log`.
