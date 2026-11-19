# Traffic Facade and Routing Policies

The facade is the single public API entry point. It forwards each request to one of the three backend environments (`gcp-go`, `aws-python`, `azure-dotnet`) according to health, a declarative routing policy, and weights, and it is also the measuring instrument for comparing the three backends on identical requests (Architecture v2, section 13).

Code: [`facade/`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/facade): [`cmd/facade/main.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/cmd/facade/main.go), [`proxy/server.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/proxy/server.go), [`policy/policy.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/policy/policy.go), [`health/health.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/health/health.go).

## Where it runs

- **Design (cloud):** one Envoy + routing-controller pod on k3s on the GCP always-free e2-micro (us-west1), reached through Cloudflare Tunnel so the VM needs no load balancer or inbound ports. Optional warm standby: the same setup on a free Azure B-series VM as a second tunnel connector. Static files bypass the facade to save the e2-micro's 1 GB/month free egress.
- **Code (PR #1):** the facade is a Go binary that is both policy engine and reverse proxy. [`facade/envoy/envoy.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/envoy/envoy.yaml) is an optional production data-plane sample (JSON access log format). The k3s deployment and tunnel are planned.

## Endpoints the facade serves

| Path | Purpose |
| --- | --- |
| `/healthz`, `/readyz`, `/version` | Facade's own health and policy version |
| `/api/v1/facade/state` | Backends (health, p95, error rate, weight, score, color, versions, capacity tier, month-to-date cost, rollout flag), route weights and reasons, last audit records |
| `POST /api/v1/facade/rollout` | `{"backend": "...", "active": true}` sets the rollout-in-progress flag for one environment |
| `/api/v1/facade/data-health/{name}` | One backend's serving-store freshness and collector report (PR #87) |
| `/api/v1/alerts` | Fanned-out backend alerts plus facade health, disagreement, and audit-derived alerts (PR #89) |
| `/ops/logs` | Filtered request logs from Loki or the facade's own record (PR #88). The local Gateway HTTPRoute sends PathPrefix `/ops` to the facade (PR #93, [issue #91](https://github.com/ram290476/hybrid-cloud-dashboard/issues/91)) |
| `/api/*` | Proxied to a backend |
| anything else | Static files from `FRONTEND_DIR` when set |

The operations page [`frontend/hybrid.html`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/frontend/hybrid.html) polls `/api/v1/facade/state` every 2 s and shows one card per backend, the route table, and the last 12 audit rows. The Data health, Logs, and Alerts tabs are described on [[Operations Tabs]].

## Health checking

- **Active:** every `evaluation.interval_s` the facade calls each backend's `/healthz` (sending `x-facade-key` when configured). A backend starts unhealthy, becomes healthy after 2 consecutive successes, and unhealthy after 3 consecutive failures ([`health.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/health/health.go)). The probe also reads color, version, data_version, lang, and runtime from the response.
- **Passive (outlier ejection):** 3 consecutive failed proxied requests (connection error, timeout, or 5xx) eject a backend until it next succeeds.
- Unhealthy, unreachable, and ejected backends get weight 0, or only the minimum probe weight if still reachable.

## Routing policies

Policy names are the exact values written to the audit field `routing_policy`.

| Policy | Goal | How weights are chosen | Typical `decision_reason` |
| --- | --- | --- | --- |
| `lowest-cost` | Minimize spend | All traffic (minus probe share) to the cheapest healthy backend passing SLO floors | `cheapest_healthy`, `cap_overflow`, `slo_floor_skip` |
| `best-performance` | Minimize latency and errors | Inversely proportional to p95 and error rate | `best_score`, `outlier_ejected` |
| `blended` | Configurable trade-off | `score = w_cost*norm_cost + w_perf*norm_latency + w_err*error_rate`; weight ∝ 1/score | `best_score`, `slo_floor_skip` |
| `free-tier-first` | Use free allowances first | Prefer backends below their free-tier threshold in `fallback_order`; spill to paid capacity once thresholds are reached | `free_tier_below_threshold`, `free_tier_threshold_spill`, `hard_cap_reached` |
| `manual-override` | Human control | Pinned weights from `overrides` with an expiry | `override` |

Guardrails in the policy file: `min_probe_weight` (keeps every healthy backend warm), `hysteresis_pct` and `min_dwell_s` (no flapping; health-driven changes bypass dwell), per-backend `hard_cap_monthly_usd` with `on_all_caps`, per-route `slo_floor` (cost never overrides it), and a global `budget`. **Weights are per environment, never per color** (see [[Blue Green Deployments]]).

### Policy files in the repo

| File | Used by | Notes |
| --- | --- | --- |
| [`routing-policy.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/policy/routing-policy.yaml) | Cloud | Placeholder `*.example.com` endpoints; 15 s interval; $50 monthly budget |
| [`routing-policy.kind.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/policy/routing-policy.kind.yaml) | In-cluster facade | Cluster service endpoints; 5 s interval |
| [`routing-policy.local.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/policy/routing-policy.local.yaml) | Process mode | `127.0.0.1` endpoints; 5 s interval |

All three define the same two routes:

```yaml
routes:
  - match: { path_prefix: /api/v1/prefs }
    policy: lowest-cost
    weights: { w_cost: 0.6, w_perf: 0.2, w_err: 0.2 }
    slo_floor: { p95_ms: 400, error_rate: 0.01 }
    fallback_order: [gcp-go, azure-dotnet, aws-python]
    affinity: { hash_on: jwt-sub }
  - match: { path_prefix: /api }
    policy: free-tier-first
    weights: { w_cost: 0.5, w_perf: 0.3, w_err: 0.2 }
    slo_floor: { p95_ms: 400, error_rate: 0.01 }
    fallback_order: [gcp-go, azure-dotnet, aws-python]
```

The longest matching `path_prefix` wins. With every backend healthy and below its free-tier threshold, `free-tier-first` gives `gcp-go` almost all traffic and the others only the probe share (2 each). One reported run of 400 requests with all three backends split 381 / 9 / 10; a run with two backends gave 390 / 10.

## Retries and failover

Idempotent requests (GET, HEAD, or any request with an `idempotency-key` header) that fail with a connection error, timeout, or 5xx are retried **once** on the highest-weight backend not yet tried. Non-idempotent requests are never retried. If no backend answers, the facade returns `502` problem+json `no healthy backend`. Retries show up in `attempts` and `prior_backends`.

The facade adds `x-request-id`, `x-route-policy`, `x-route-reason`, and `x-route-config` (config hash) to both the upstream request and the response.

## Audit log

Every proxied request produces one JSON record (Architecture v2 section 13.6), printed as one line to stdout (the shipping path for Fluent Bit or the OpenTelemetry Collector) and kept in memory (last 200) for `/api/v1/facade/state`.

| Field | Meaning |
| --- | --- |
| `timestamp`, `request_id`, `trace_id` | Correlation (trace id from `traceparent` when present) |
| `client.ip_hash` / `method` / `host` / `path` | Salted SHA-256 of the client IP (`AUDIT_IP_SALT`); the raw IP is not stored |
| `backend_environment`, `backend_lang`, `backend_runtime`, `backend_version`, `data_version`, `backend_color` | Who served it (from the backend's identity headers) |
| `backend_endpoint` | Upstream actually used |
| `routing_policy`, `route`, `policy_version`, `config_hash`, `decision_reason` | Why |
| `skipped_backends` | Excluded backends with reason |
| `backend_snapshot` | p95_ms, error_rate, weight, score, capacity_tier, free_tier_used_pct, month_to_date_cost_usd |
| `est_cost_usd`, `upstream_status`, `outcome`, `failure_class`, `latency_ms`, `attempts`, `prior_backends` | What happened |

Design for shipping and retention: send to a queryable store (Loki in Grafana Cloud) and an append-only WORM archive (GCS bucket with a locked retention policy), keep 100% of audit records (sample traces, not audit records), strip query strings and auth headers. The archive is planned.

## Cost estimate

Month-to-date cost per backend is estimated in the facade as `requests × per_million_requests_usd / 1e6 + egress_GB × per_gb_egress_usd` from the policy file. Billing data reconciles the estimate later (design). Fixed costs (idle nodes, IPv4, plans) are invisible to routing.

## Gaps between design and code (PR #1)

- **Sticky prefs routing is not active.** The policy files say `hash_on: jwt-sub`, but [`proxy/server.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/facade/proxy/server.go) checks for `jwt_sub`, so `/api/v1/prefs` is not pinned to one backend per user. One of the two strings needs to change.
- The `budget.on_exceed` switch exists in the policy engine, but the proxy does not yet feed month-to-date spend into it.
- p95 is computed from the last 50 raw samples per backend; EWMA smoothing is implemented as a function but not used by the proxy.
- Usage counters are in memory and reset on restart; the design stores them in Firestore next to the facade (planned).
- An entry in `overrides` (for example `{route: /api, weights: {aws-python: 100}, expires: ...}`) sets `decision_reason: override`, but the minimum probe share still applies (100 becomes 98/2), and the audit field `routing_policy` keeps the route's configured policy name rather than `manual-override`.
- The Section 13.3 `/api/v1/chart` route, the `local` backend via tunnel, and `prefer: same_cloud` with `x-frontend-origin` are design only.
