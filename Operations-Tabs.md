# Operations Tabs

The Operations page ([`frontend/hybrid.html`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/frontend/hybrid.html)) has four tabs: **Operations**, **Data health**, **Logs**, and **Alerts**. The first tab is the original backend cards, routing table, and audit log. The other three landed on `cursor/hybrid-cloud-v2-4a4d` on 18 Nov 2026:

| Tab | Issue | PR | Merge |
| --- | --- | --- | --- |
| Data health | [#84](https://github.com/ram290476/hybrid-cloud-dashboard/issues/84) | [#87](https://github.com/ram290476/hybrid-cloud-dashboard/pull/87) | `4483f9d` |
| Logs (shared filter bar) | [#86](https://github.com/ram290476/hybrid-cloud-dashboard/issues/86) | [#88](https://github.com/ram290476/hybrid-cloud-dashboard/pull/88) | `40cc786` |
| Alerts | [#85](https://github.com/ram290476/hybrid-cloud-dashboard/issues/85) | [#89](https://github.com/ram290476/hybrid-cloud-dashboard/pull/89) | `2bb72a9` |

Open the page at http://127.0.0.1/hybrid.html (Envoy Gateway, the primary local URL) or http://127.0.0.1:8080/hybrid.html (Tilt's direct facade forward). The selected tab and the Logs/Alerts filters are stored in the query string, so a view can be shared:

| URL | Tab |
| --- | --- |
| `/hybrid.html` | Operations (default) |
| `/hybrid.html?tab=health` | Data health |
| `/hybrid.html?tab=logs` | Logs |
| `/hybrid.html?tab=alerts` | Alerts |

## Data health

Each backend reports freshness and collector status from its own `hcd-serving` store. The tab asks the facade for all three reports side by side and highlights counts or `generated_at` values that disagree.

**Endpoints**

| Path | Who |
| --- | --- |
| `GET /api/v1/data-health` | Each backend (`gcp-go`, `aws-python`, `azure-dotnet`). Needs a bearer token when called directly. |
| `GET /api/v1/facade/data-health/{name}` | Facade, one named backend. The Operations tab uses this path so routing does not hide two of the three stores. |

The JSON includes object counts for `chart/`, `stock/`, and `funds/`; `generated_at` and age for `dashboard.json` and `status.json`; tickers; newest and oldest file times; collectors from `status.json` `jobs[]`; and the last import marker (`serving/_import.json`, written by `scripts/local-seed.py` and `scripts/dash-import.py` without a bucket name). Freshness is `fresh` when both files are present and no older than 36 hours, `stale` when they are older, and `missing` when a file or the store is absent. Missing or stale data is a warning on a 200 response, not a failed request.

![Data health tab on 18 Nov 2026, after #90 and #91](images/nov18-ops-data-health.png)

The screenshot is from http://127.0.0.1/hybrid.html?tab=health at about 4:34 PM PT on 18 Nov 2026 (America/Los_Angeles), after [PR #92](https://github.com/ram290476/hybrid-cloud-dashboard/pull/92) and [PR #93](https://github.com/ram290476/hybrid-cloud-dashboard/pull/93) ([issues #90](https://github.com/ram290476/hybrid-cloud-dashboard/issues/90) and [#91](https://github.com/ram290476/hybrid-cloud-dashboard/issues/91)). All three backends show `FRESH`, with matching counts `chart 29 · stock 15 · funds 5`, the same 29 tickers, and `dashboard.json` / `status.json` generated at 10:49 AM PT and 11:51 AM PT. Collector lists agree; warnings are the skipped IR jobs and FOMC odds `never_run`. Import is `not recorded` because the serving data was loaded before `serving/_import.json` was added in PR #87.

## Logs

The Logs tab lists structured request lines from the backends and the facade (timestamp, level, backend, cloud, color, route, status, trace id, message). Rows are newest first, expand to the JSON line, and can link a trace id to Grafana. The filter bar is a shared component used again on the Alerts tab.

**Endpoint:** `GET /ops/logs` on the facade.

| Query | Meaning |
| --- | --- |
| `backend` | One or more of `gcp-go`, `aws-python`, `azure-dotnet`, `facade` |
| `from`, `to` | ISO timestamps, or a relative range in `from`: `15m`, `1h`, `24h`, `7d` |
| `q` | Free-text search |
| `level` | Optional (`debug`, `info`, `warn`, `error`) |
| `limit`, `cursor` | Paging |

When `LOKI_URL` is set (local Tilt sets it to the lgtm Service, which now also exposes Loki on port 3100), the facade queries Loki. Otherwise it uses its own in-memory record. Backends and the facade emit the structured line to stdout and, when `OTEL_EXPORTER_OTLP_ENDPOINT` is set, to the local collector.

![Logs tab with gcp-go and TSLA filters](images/nov18-ops-logs-gcp-go-tsla.png)

The screenshot is from http://127.0.0.1/hybrid.html?tab=logs&backend=gcp-go&q=TSLA&from=15m at about 4:34 PM PT on 18 Nov 2026 (America/Los_Angeles), after a few `GET /api/v1/stock/TSLA` calls through the Gateway. The filter bar is set to backend `gcp-go`, range 15m, and search `TSLA`. The table shows four Loki-backed `INFO` 200 lines for `/api/v1/stock/TSLA` from `gcp-go`, each with a trace id and a JSON expander. The Gateway HTTPRoute now sends `/ops` to the facade ([PR #93](https://github.com/ram290476/hybrid-cloud-dashboard/pull/93), [issue #91](https://github.com/ram290476/hybrid-cloud-dashboard/issues/91)).

## Alerts

The Alerts tab reuses the shared filter bar, shows a firing count on the tab, lists firing alerts first, and greys out resolved ones. Each row can link to the backend cards, Data health, or the audit log.

**Endpoints**

| Path | Who |
| --- | --- |
| `GET /api/v1/alerts` | Each backend: stale or missing serving data, and collectors that are failing or overdue, using the same 36-hour freshness window as Data health. Cleared conditions stay in a short in-memory history as resolved. |
| `GET /api/v1/alerts` | Facade: fans out to all three backends and adds its own alerts (a failed backend probe, backends that disagree, 5xx responses, a 404 burst, and failover in the audit log). |

Facade query parameters: `backend`, `from`, `to`, `q`, plus `severity` and `state`. The per-backend route reports that backend's current alerts and does not apply those filters itself; the tab talks to the facade.

![Alerts tab on 18 Nov 2026, after #90 and #91](images/nov18-ops-alerts.png)

The screenshot is from http://127.0.0.1/hybrid.html?tab=alerts at about 4:34 PM PT on 18 Nov 2026 (America/Los_Angeles). The tab badge shows 24 firing alerts, eight from each of `aws-python`, `azure-dotnet`, and `gcp-go`. They are collector warnings (skipped IR jobs, FOMC odds `never_run`, a few overdue intervals), not stale serving data — the stores are fresh. The search placeholder now says "Search alerts" ([PR #93](https://github.com/ram290476/hybrid-cloud-dashboard/pull/93)). Facade filters work: `?backend=aws-python&from=7d&q=skipped` returns the four skipped-collector rows, and `?backend=azure-dotnet&from=24h&q=stale` returns none.

## Related pages

- [[Running Locally]] for how to open the page
- [[Local Ports]] for host 80 vs the facade forward on 8080
- [[Traffic Facade and Routing Policies]] for `/api/v1/facade/state` and the audit log
- [[Dash Import]] for loading investor-dashboard serving data into the three local stores
- [[Observability]] for the local lgtm / Grafana stack on port 3000
