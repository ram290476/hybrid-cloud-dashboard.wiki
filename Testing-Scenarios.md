# Testing Scenarios

Each scenario says which mode it needs ([[Running Locally]]): **A** = `make demo`, **B** = kind + Tilt with `make pf-emulators`, `make pf-gateway` (UI at http://127.0.0.1:8088/ and `/hybrid.html`), and `make local-seed` done **after** `tilt up`. Commands assume the repo root and an active Python venv.

Useful shell helpers:

```bash
TOKEN=$(python3 scripts/dev_token.py)        # dev JWT, sub=user-1 (or: TOKEN=$(make -s dev-token))
H="Authorization: Bearer $TOKEN"
state() { curl -s localhost:8080/api/v1/facade/state | jq -c '.backends[] | {name, healthy, weight, color}'; }
who()   { for i in $(seq "${1:-100}"); do curl -s -D - -o /dev/null localhost:8080/api/v1/status | tr -d '\r' | awk -F': ' 'tolower($1)=="x-backend-env"{print $2}'; done | sort | uniq -c; }
```

## 1. Unit, contract, and Terraform checks (no stack needed)

```bash
make test                 # Go (libs/merge, facade, go-gcp, sync), pytest, dotnet test, node --test, contract-test
make test-go              # or one language at a time: test-python, test-dotnet, test-node
make contract-test        # static: openapi lists the required paths; fixture not empty
make terraform-validate   # init -backend=false + validate in 8 roots (needs network to fetch providers)
```

What the suites cover: the facade policy engine (per-environment weights, free-tier spill, SLO-floor skip, hard cap, unhealthy probe weight, hysteresis and dwell, rollout freeze, sticky choice, manual override, EWMA, longest-prefix match) and proxy (routing + audit, retry GET but not POST); health state machine (3 failures / 2 successes); merge library and the shared vectors in all three languages; hcd-sync engine and bucket signing; each backend's API.

OpenTofu instead of Terraform: no make target; run `tofu -chdir=<root> init -backend=false && tofu -chdir=<root> validate` per root.

## 2. One backend on its own

**Mode A or standalone.** Start just one backend (ports as in `make demo`):

```bash
# Go
(cd backends/go-gcp && PORT=8081 FIXTURES_DIR=$PWD/../../contract/fixtures go run ./cmd/api)
# Python
PORT=8082 FIXTURES_DIR=$PWD/contract/fixtures python3 -m uvicorn dashboard_api.main:app --app-dir backends/python-aws/src --host 127.0.0.1 --port 8082
# .NET
(cd backends/dotnet-azure && FIXTURES_DIR=$PWD/../../contract/fixtures ASPNETCORE_URLS=http://127.0.0.1:8083 dotnet run --no-launch-profile)
```

Then:

```bash
curl -s localhost:8081/healthz | jq .                                 # identity: backend, lang, runtime, color, version, data_version
curl -s localhost:8081/readyz                                         # {"status":"ready"}
curl -s -o /dev/null -w '%{http_code}\n' localhost:8081/api/v1/status # 401 without a token
curl -s -i -H "$H" localhost:8081/api/v1/status                       # 200 + x-backend-* / x-app-* headers
curl -s -H "$H" localhost:8081/api/v1/chart/TSLA | jq . | head
curl -s -H "$H" localhost:8081/api/v1/prefs | jq .                    # default prefs, version 0
```

**Mode B:** the same checks against a pod, through its Service:

```bash
kubectl -n hcd port-forward svc/go-gcp 18081:8080 &
kubectl -n hcd port-forward svc/python-aws 18082:8080 &
kubectl -n hcd port-forward svc/dotnet-azure 18083:8080 &
curl -s -i -H "$H" localhost:18082/api/v1/status
```

In Mode B the Go and Python backends read snapshots from fake-gcs / SeaweedFS, so a 404 there means `make local-seed` was not run.

## 3. All three behind the facade

**Mode A or B.** Check every backend is healthy, then sample the split:

```bash
state
who 400
```

With the checked-in policies the `/api` route is `free-tier-first` with fallback order `gcp-go, azure-dotnet, aws-python`. Every backend is below its free-tier threshold locally, so `gcp-go` gets nearly everything and the other two get the minimum probe weight (2 each). A reported run of 400 requests with all three backends gave **381 / 9 / 10**; a run with only Go and Python up gave 390 / 10. The facade answers with `x-route-policy`, `x-route-reason`, and `x-route-config` headers.

Live contract probe through the facade:

```bash
FACADE_URL=http://localhost:8080 make contract-test     # prints "live status via go" (or python/dotnet)
```

Audit records: `/tmp/hcd-demo/facade.log` (Mode A) or `kubectl -n hcd logs deploy/facade` (Mode B), one JSON line per request; also the last 200 (in memory only, lost when the facade restarts, issue #52) in `curl -s localhost:8080/api/v1/facade/state | jq '.audit[-1]'`.

## 4. Routing policies and weights

**Mode A** is easiest because the facade reads its policy file only at startup.

1. Copy the local policy and edit it: `cp facade/policy/routing-policy.local.yaml /tmp/policy.yaml`.
2. Change the `/api` route's `policy` to `lowest-cost`, `best-performance`, or `blended`, adjust `weights` (`w_cost`, `w_perf`, `w_err`), `slo_floor`, `fallback_order`, a backend's `free_tier` or `hard_cap_monthly_usd`, or add a time-boxed override:
   ```yaml
   overrides:
     - route: /api
       weights: { aws-python: 100 }
       expires: "2026-12-31T00:00:00Z"
   ```
3. Run the facade on that file (backends from `make demo`, or started individually):
   ```bash
   (cd facade && PORT=8080 FRONTEND_DIR=$PWD/../frontend DEV_INJECT_TOKEN=1 ROUTING_POLICY=/tmp/policy.yaml go run ./cmd/facade)
   ```
4. `state`, `who 100`, and `curl -s localhost:8080/api/v1/facade/state | jq '.routes'` (policy, reason, weights per route).

Verified example: the override above gives `aws-python` 98 / `gcp-go` 2 (the probe share still applies) with `decision_reason: override`.

Things to expect: `min_dwell_s: 120` and `hysteresis_pct: 10` hold weights steady for 2 minutes and ignore small moves; health-driven changes skip the dwell. The `/api/v1/prefs` route's `hash_on: jwt-sub` affinity is active since PR #15 (the facade accepts `jwt-sub` and `jwt_sub`), so prefs requests for one user stick to one backend.

**Mode B:** edit `facade/policy/routing-policy.kind.yaml` (it becomes ConfigMap `facade-policy`), let Tilt re-apply it, then `kubectl -n hcd rollout restart deploy/facade`.

Rollout flag (pauses cost-driven shifts for one environment):

```bash
curl -s -X POST localhost:8080/api/v1/facade/rollout -d '{"backend":"gcp-go","active":true}'
curl -s localhost:8080/api/v1/facade/state | jq '.backends[] | {name, rollout_in_progress}'
```

## 5. Blue/green switch inside one environment

**Mode B** (the manifests carry both colors). Example for Go:

```bash
kubectl -n hcd scale deploy/go-gcp-green --replicas=1
kubectl -n hcd rollout status deploy/go-gcp-green
kubectl -n hcd port-forward svc/go-gcp-preview 18091:8080 &      # preview Service = green
curl -s localhost:18091/healthz | jq .color                      # "green"

curl -s -X POST localhost:8080/api/v1/facade/rollout -d '{"backend":"gcp-go","active":true}'
kubectl -n hcd patch svc go-gcp -p '{"spec":{"selector":{"app":"go-gcp","version":"green"}}}'   # flip
for i in 1 2 3; do curl -s -D - -o /dev/null localhost:8080/api/v1/status | grep -i '^x-app-color'; done
curl -s localhost:8080/api/v1/facade/state | jq -c '.audit[-3:][] | {backend_environment, backend_color}'
curl -s -X POST localhost:8080/api/v1/facade/rollout -d '{"backend":"gcp-go","active":false}'
```

Only requests that land on `gcp-go` show `green`, so pick Go (it gets most traffic) or use an override (scenario 4) to force the environment you are testing. Facade weights never mention colors.

Roll back: patch the selector back to `"version":"blue"` and `kubectl -n hcd scale deploy/go-gcp-green --replicas=0`. Tilt restores the original selector whenever it re-applies the manifests. The same works for `python-aws` and `dotnet-azure`.

**Mode A:** stop the Go process and restart it with `APP_COLOR=green` on the same port. The facade marks it unhealthy, then healthy after two probes, and the audit shows the new color.

## 6. Simulating a cloud outage

**Mode A**, kill one backend:

```bash
lsof -tiTCP:8082 -sTCP:LISTEN | xargs kill      # aws-python
sleep 20; state                                  # aws-python healthy:false weight:0
```

Verified: after three failed probes (5 s apart) the backend shows `healthy: false` and weight 0, and the others share its traffic. Kill everything and the facade answers `502` problem+json `no healthy backend`. Restart the backend and it returns after two good probes.

**Mode B**, scale a backend to zero, or take away its emulator:

```bash
kubectl -n hcd scale deploy/python-aws-blue --replicas=0          # backend outage
kubectl -n hcd-deps scale deploy/seaweedfs --replicas=0           # storage outage: python /readyz fails -> pod NotReady -> no endpoints
```

Both make the facade's `/healthz` probe to `python-aws` fail. Restore with `--replicas=1` (and re-run `make local-seed` after the emulator restarts, since its data was in memory).

To see failover in the audit log, take down the backend that gets most traffic (`gcp-go`) and send requests right away: GETs that hit it before it is marked unhealthy are retried once elsewhere.

```bash
kubectl -n hcd scale deploy/go-gcp-blue --replicas=0
who 50
kubectl -n hcd logs deploy/facade --since=2m | grep '"attempts":2' | jq -c '{backend_environment, prior_backends, outcome}'
# Mode A: grep '"attempts":2' /tmp/hcd-demo/facade.log | jq -c '{backend_environment, prior_backends}'
```

Fields to look at: `outcome`, `failure_class` (`connection_error`, `timeout`, `upstream_5xx`), `attempts`, `prior_backends`, `skipped_backends`, `decision_reason`.

## 7. Field-level merge sync across the three stores

**Mode B** (needs the three object-store emulators and the port-forwards from scenario 2). The idea: change one field through Azure and another through GCP, run one sync pass, and see both changes everywhere.

```bash
# 1. Create the default doc in each store (sub=user-1)
for p in 18081 18082 18083; do curl -s -H "$H" localhost:$p/api/v1/prefs >/dev/null; done

# 2. Theme via .NET, ticker via Go (read, edit with jq, write back; version must match)
curl -s -H "$H" localhost:18083/api/v1/prefs | jq '.display.theme="terminal-amber"' \
  | curl -s -X PUT -H "$H" -H 'content-type: application/json' --data-binary @- localhost:18083/api/v1/prefs | jq -c .
curl -s -H "$H" localhost:18081/api/v1/prefs | jq '.tickers += ["NVDA"]' \
  | curl -s -X PUT -H "$H" -H 'content-type: application/json' --data-binary @- localhost:18081/api/v1/prefs | jq -c .

# 3. One hcd-sync pass against the port-forwarded stores
. scripts/hcd-sync-env.sh
make sync-status            # = cd sync && HCD_SYNC_ONCE=1 go run ./cmd/hcd-sync -once ; logs "hcd-sync wrote N replica documents"
make sync-status            # second pass: "wrote 0" (nothing differs)

# 4. Read back: both changes in GCS and Blob
curl -s -H "$H" localhost:18081/api/v1/prefs | jq -c '{theme: .display.theme, tickers}'
curl -s -H "$H" localhost:18083/api/v1/prefs | jq -c '{theme: .display.theme, tickers}'
# and the S3 copy
aws --endpoint-url http://localhost:9000 s3 cp s3://hcd-serving/prefs/user-1.json - | jq '.fields["display.theme"]'
```

Caveats:

- `make sync-status` sources `scripts/hcd-sync-env.sh` itself; it needs `make pf-emulators` running. Tilt's `hcd-sync` resource runs the same one-shot pass.
- The Python backend merges the S3 object with its DynamoDB row (field-level HLC, PR #3), so after a sync `GET` on `python-aws` reflects the synced S3 copy.
- Sending a `version` older than the backend's gives `409 version conflict`; always read before writing.
- The merge rules themselves (HLC per field, OR-set lists, 25/6 limits) are covered by `make test` against `contract/fixtures/merge/vectors.json`.

This scenario follows the code paths but was not executed end to end against the emulators while writing this page.

Running sync continuously instead: `cd sync && go run ./cmd/hcd-sync -interval 30s` (with the env sourced), or the launchd agent [`sync/launchd/com.ram.hcd-sync.plist`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/sync/launchd/com.ram.hcd-sync.plist) (expects the repo at `~/src/hybrid-cloud-dashboard`, runs one pass every 30 s, logs to `/tmp/hcd-sync.log`):

```bash
cp sync/launchd/com.ram.hcd-sync.plist ~/Library/LaunchAgents/
launchctl load ~/Library/LaunchAgents/com.ram.hcd-sync.plist
tail -f /tmp/hcd-sync.log
launchctl unload ~/Library/LaunchAgents/com.ram.hcd-sync.plist   # stop
```

The setup plan's `hcd-sync status --profile local` command and Keychain credentials are **planned**.

## 8. Facade key (optional)

Set the same `FACADE_KEY` on the backends and the facade; direct calls without `x-facade-key` then get `403 missing facade key`, while calls through the facade work.

```bash
(cd backends/go-gcp && FACADE_KEY=k1 PORT=8081 FIXTURES_DIR=$PWD/../../contract/fixtures go run ./cmd/api) &
curl -s -o /dev/null -w '%{http_code}\n' -H "$H" localhost:8081/api/v1/status                    # 403
curl -s -o /dev/null -w '%{http_code}\n' -H "$H" -H 'x-facade-key: k1' localhost:8081/api/v1/status  # 200
```
