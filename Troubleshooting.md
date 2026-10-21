# Troubleshooting

Problems you are likely to hit with [[Running Locally]], [[Mock Cloud Environments]], and [[Testing Scenarios]], and what to do. Checked against integration branch [`cursor/hybrid-cloud-v2-4a4d`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d) @ `e37e494` (21 Oct 2026). Each fix uses only commands and names that exist in the repo, unless marked otherwise.

**First step for most problems:** update and rebuild.

```bash
git pull --ff-only
tilt trigger <resource>     # frontend, facade, dotnet-azure-blue, python-aws-blue, go-gcp-blue
make pf-emulators && make local-seed   # if the emulator pods were recreated
```

## Known open issues

| Issue | Symptom | Status / workaround |
| --- | --- | --- |
| [#51](https://github.com/ram290476/hybrid-cloud-dashboard/issues/51) | Market page at http://127.0.0.1:8088/ shows "Market status unavailable", TSLA/SPCX "Waiting for history", most panels "Unavailable / Insufficient history"; snapshot dated **2026-10-09** | Open. `make local-seed` only uploads the static fixtures in `contract/fixtures` (snapshot from Oct 9); there is no local market-data ingest, so history-based panels stay empty. Not a setup error |
| [#52](https://github.com/ram290476/hybrid-cloud-dashboard/issues/52) | Routing audit log on `/hybrid.html` is empty after the facade restarts (e.g. `tilt trigger facade`) | Open. The audit log is in memory only (last 200 entries in `/api/v1/facade/state`). The facade also prints one JSON audit line per request to stdout, so `kubectl -n hcd logs deploy/facade` shows entries since the pod started |
| [#53](https://github.com/ram290476/hybrid-cloud-dashboard/issues/53) | Sporadic single **404 from `gcp-go`** in the audit log while the market page loads | Open. Path not identified yet; likely an endpoint the synced UI (PR #50/#55) calls that the Go backend does not implement. Find it with `kubectl -n hcd logs deploy/facade \| grep '"upstream_status":404'` and add it to the issue |

## Fixed since the Oct 11 Mac test

If you still see one of these, your checkout or cluster predates the fix: `git pull --ff-only`, then rebuild (and for cluster-level fixes, re-run `make cluster-up`).

| Symptom | Fix (PR) | What to do now |
| --- | --- | --- |
| Firestore, Azurite, or Cosmos emulator pods crash-loop / never Ready | Emulator manifests fixed; Cosmos image `vnext-latest` (arm64 + amd64), Azurite `--disableProductStyleUrl` (#2) | `kubectl apply -k deploy/overlays/local` or `tilt up` |
| Python backend showed stale prefs after a sync (read DynamoDB only) | Python merges `prefs/<sub>.json` from S3 with the DynamoDB row using the same field-level HLC rules (#3) | none |
| CI did not run on PRs into the integration branch | CI triggers on PRs to `cursor/hybrid-cloud-v2-4a4d` (#4) | none |
| Facade in kind could not find its routing policy | Policy file `routing-policy.kind.yaml` now lives in the overlay (#5) | none |
| `make pf-emulators` failed: `unable to listen on port 8080` / clashed with `make demo` | Firestore → 8787, Cosmos → 18081/18080/11234 (#6) | Use the new ports |
| Gateway never `Programmed`; `/hybrid.html` not served in kind | Repo now creates `GatewayClass` `eg`; facade image ships `frontend/` with `FRONTEND_DIR=/frontend`; health paths routed to the facade (#7) | none |
| `make cluster-up` failed when cluster `hcd` already existed; no teardown target | `cluster-up` is idempotent; `make cluster-down` added (#8) | none |
| Go backend requests hung/ignored cancellation; prefs seeded on read errors | Go object store uses the request context and no longer seeds prefs on a read error (#9) | none |
| README env names did not match code; Python 3.14 confusion | `.python-version` = 3.13; .NET also accepts `Storage__ConnectionString` and gets `Cosmos__*` env (#10) | Use a 3.13 venv |
| Compact currency rendered with too many decimals | One fractional digit (#11) | none |
| `make terraform-validate` rewrote `.terraform.lock.hcl` | `init -lockfile=readonly` (#12); lock files hold Linux and macOS hashes (#36) | none |
| `tilt ci` never finished; image builds sent the whole repo | Green deployments `pod_readiness="ignore"`, `hcd-sync` local resource, `.dockerignore` (#13) | none |
| `make local-seed` failed with `NoCredentialsError` / `NoRegionError` | Script sets dummy `minioadmin` creds and `us-east-1` itself (#14) | Just run `make local-seed` |
| Prefs requests were not sticky (`hash_on: jwt-sub` ignored) | Facade accepts both `jwt-sub` and `jwt_sub` (#15) | none |
| SeaweedFS filled the kind node disk (volumes preallocated at 1 GiB) | 64 MiB × 8 volumes, emptyDir 1 Gi (#37) | none |
| `make local-seed` got 403 from Azurite (`azurite skipped: ...`) | Shared Key string-to-sign fixed (#38) and path-style resource signed with the account prefix (#45) | Re-run `make local-seed` |
| `http://127.0.0.1/` did not reach Envoy (kind has no LoadBalancer) | Envoy Service is NodePort 30080, mapped to Mac port 80; `make pf-gateway` added (#39) | Old clusters: `make cluster-down && make cluster-up`, or use `make pf-gateway` |
| `make pf-gateway` found no Service | It now looks in `envoy-gateway-system` (#43) | none |
| APIs not Ready / data missing after `tilt up` | `/readyz` creates missing bucket/table; seed after Tilt (#44) | Order: `tilt up` → `make pf-emulators` → `make local-seed` |
| Market page tried Cognito or got the HTML shell for `/config.json` | Local `/config.json` (`authMode: dev`, `apiBaseUrl: /api/v1`) mounted on frontend and facade; missing config is a 404 (#47) | `tilt trigger frontend` and `tilt trigger facade` |

## Cluster and images

**`make cluster-up` fails with "Cannot connect to the Docker daemon".** OrbStack is not running: `open -a OrbStack`, check with `docker info`.

**Registry port 5001 already allocated.** `lsof -nP -iTCP:5001 -sTCP:LISTEN`. If it is an old `kind-registry`, `make cluster-up` restarts it; otherwise stop the other process.

**`kubectl` talks to the wrong cluster.** Context is `kind-hcd`: `kubectl config use-context kind-hcd`.

**Pods in `hcd` show `ImagePullBackOff` right after `make cluster-up`.** Expected until `tilt up` builds and pushes the images.

**Pods `OOMKilled` / `Pending`.** Raise OrbStack's memory, or scale down what the code does not use (Cosmos and Firestore are not wired):

```bash
kubectl -n hcd-deps scale deploy/cosmos deploy/firestore --replicas=0
```

Tilt re-applies the overlay, which resets replicas.

## Gateway and pages

**http://127.0.0.1:8088 refuses connections.** `make pf-gateway` is not running (or its terminal / `screen` session ended). Start it again; check `screen -ls` if you keep it in screen.

**`make pf-gateway` errors with an empty Service name.** The Gateway is not programmed yet: `kubectl -n hcd get gateway hcd` and `kubectl -n envoy-gateway-system get svc,pods`.

**Page loads but shows old UI.** The image was not rebuilt: `tilt trigger frontend` (and `tilt trigger facade` for `/hybrid.html` on 8080, since the facade image bundles `frontend/`). Hard-refresh the browser.

**`/hybrid.html` backend cards all unhealthy right after start.** Backends need two good probes 5 s apart; wait ~10 s.

## Ports and port-forwards

**Port-forwards stopped working after a Tilt update.** The emulator pods were recreated; forwards bound to the old pods die. `pkill -f "kubectl -n hcd-deps port-forward"`, then `make pf-emulators` and `make local-seed`.

**`make demo` reports `address already in use` on 8080-8083.** Leftover processes: `for p in 8080 8081 8082 8083; do lsof -tiTCP:$p -sTCP:LISTEN | xargs -r kill; done`. Mode A and Mode B both use 8080; run one at a time.

## Backends

**Snapshots return 404 / panels empty after an emulator restart.** Emulator data is in memory; `make local-seed` again (after Tilt). Panels that need price history stay empty regardless; see #51.

**Every direct API call answers 401.** Pass `-H "Authorization: Bearer $(make -s dev-token)"`. Through the facade the token is injected.

**403 `missing facade key`.** `FACADE_KEY` is set on the backend; unset it or send `x-facade-key`.

**`PUT /api/v1/prefs` returns 409 `version conflict`.** `GET` first and send back its `version`.

**Go backend returns 404 for `/api/v1/dashboard` from VS Code or `cmd/api`.** Set `FIXTURES_DIR` to the absolute path of `contract/fixtures`.

## Facade and routing

**Requests get `502 no healthy backend`.** All backends failed three probes. Check each `/healthz` and the policy endpoints (`routing-policy.kind.yaml` uses the cluster Services).

**A policy edit has no effect.** The policy is read at startup: `tilt trigger facade` (or `kubectl -n hcd rollout restart deploy/facade`). This clears the in-memory audit log (#52). Weights also hold for `min_dwell_s` (120 s) and ignore changes under `hysteresis_pct` (10%).

**Manual `kubectl scale`/`patch` changes revert.** Tilt re-applies manifests; do blue/green and outage drills with Tilt idle.

## Sync

**`make sync-status` writes nothing.** It sources `scripts/hcd-sync-env.sh` itself; make sure `make pf-emulators` is running (it talks to `127.0.0.1:4443`, `:9000`, `:10000`). The Tilt `hcd-sync` resource runs the same one-shot pass.

**The launchd agent does nothing.** It expects the repo at `~/src/hybrid-cloud-dashboard`, needs `go` on launchd's `PATH`, and logs to `/tmp/hcd-sync.log`.

## Builds and tests

**`make test-dotnet` fails with `dotnet: command not found`.** Install the .NET 10 SDK, or `make test-dotnet DOTNET=$HOME/.dotnet/dotnet` (the Makefile already prepends `~/.dotnet` to `PATH`).

**`make test-python` fails on imports.** `make` uses `python3` on `PATH`; activate the 3.13 venv first.

**`make terraform-validate` fails offline.** `init` downloads providers; log in `/tmp/hcd-tf-init.log`. Validate only; never apply from this repo.
