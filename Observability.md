# Observability

**Decision D-4 (9 Oct 2026):** one neutral backend, the **Grafana Cloud free tier**. Logs, metrics, and traces from all three backends and the facade go to Grafana Cloud over OTLP. The facade's per-upstream latency is the fairest comparison because every backend is measured from the same place.

## Conventions (Architecture v2 section 15.4)

So the facade and dashboards can compare the three languages on equal terms:

- **One telemetry API:** OpenTelemetry SDK in Go, Python, and .NET.
- **Resource attributes on every signal:** `service.name=dashboard-api`, `service.version=<git sha>`, `deployment.environment=<local|prod>`, `cloud.provider=<gcp|aws|azure|local>`, and custom `app.backend=<gcp-go|aws-python|azure-dotnet>`, `app.lang`, `app.runtime`, `app.color=<blue|green>`.
- **Same metric names:** OTel HTTP semantic conventions (`http.server.request.duration` histogram with `http.route`, `http.request.method`, `http.response.status_code`), plus `app.store.duration` (by `store=snapshot|prefs`) and `app.cold_start`. Same histogram buckets in all three.
- **Same response headers**, copied by the facade into the audit log: `x-backend-env`, `x-backend-lang`, `x-backend-runtime`, `x-app-color`, `x-app-version`, `x-data-version`, and `server-timing`.
- **Same log fields:** `ts, level, msg, request_id, trace_id, route, status, duration_ms, backend, color, user_sub_hash`. W3C `traceparent` is propagated from the facade so one trace spans facade → backend → store.
- **Research dashboard:** p50/p95/p99 by backend and route, cold-start rate, error rate, cost per 1k requests (from the facade's cost counters), free-tier used %. Optional: Envoy request mirroring plus a response-hash diff to catch contract drift.

## Grafana Cloud Free limits

Verified against the official pricing page on 9 Oct 2026 ($0, no credit card):

| Signal | Free allowance |
| --- | --- |
| Metrics | 10,000 active series per month |
| Logs | 50 GB ingested per month |
| Traces | 50 GB ingested per month |
| Profiles | 50 GB ingested per month |
| Retention | 14 days (metrics, logs, traces, profiles, k6) |
| Users | 3 active users per month |

After that: Pro, $19/month platform fee plus usage. The data-points-per-minute component of billable series was not quantified on that page (not verified).

Each cloud's native tools stay available (Cloud Logging/Trace, CloudWatch Logs, Azure Monitor/App Service logs); keep their retention short.

## Facade audit log

The facade's per-request audit record is the routing evidence (policy, reason, backend, color, cost estimate, retries). Fields and shipping design are on [[Traffic Facade and Routing Policies]]. Example LogQL from the design, share of traffic per backend and policy:

```
sum by (backend_environment, routing_policy) (
  count_over_time({job="facade-audit"} | json [1h]))
```

## In the code (PR #1)

| Item | Status |
| --- | --- |
| Identity response headers (except `server-timing`) | Implemented in all three backends |
| JSON audit line per request on facade stdout | Implemented |
| OpenTelemetry SDKs in the backends and facade | **Not linked yet.** Point `OTEL_EXPORTER_OTLP_ENDPOINT` at the collector when they land |
| OpenTelemetry Collector + Grafana LGTM manifests | [`deploy/overlays/local/observability/collector.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/deploy/overlays/local/observability/collector.yaml): OTLP gRPC 4317 / HTTP 4318 in, exporter to LGTM; an `otlphttp/grafana` exporter is defined with placeholder endpoint and auth but not in any pipeline |
| Grafana Cloud stack and OTLP token | Planned (Setup-Plan step 18, required) |
