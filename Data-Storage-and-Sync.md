# Data Storage and Sync

No database server is needed (Architecture v2 section 16). Each cloud gets object storage as the primary store plus one small free-tier key-value table for the little mutable state there is. A sync service, `hcd-sync`, on Ram's Mac mini keeps the three copies converged. Clouds never talk to each other directly.

## What is stored where (design)

| Data | Store | Per cloud | Notes |
| --- | --- | --- | --- |
| Serving snapshots (dashboard, status, chart JSON) | Object storage | S3 / GCS / Blob | Written by the existing Python data jobs on AWS, mirrored to GCS and Blob. Each backend reads only its own cloud's copy |
| Reference data (ticker universe, catalog) | Object storage | S3 / GCS / Blob | Small, read-mostly |
| Raw and curated lake (Parquet) | Object storage | S3 only | Not mirrored |
| User preferences | Key-value table | DynamoDB / Firestore / Cosmos DB | Small documents keyed by Cognito `sub`, merged field by field |
| Free-tier usage counters for routing | Key-value table | Firestore next to the facade | Single writer, no merge |
| Routing audit-log archive | Object storage with WORM | GCS bucket with a locked retention policy | Append-only, never mirrored |
| Sessions | None | – | Stateless JWTs, no session store |

No relational database in v1: nothing needs joins or cross-user transactions. Audit queries start with DuckDB over the archive; a managed Postgres in one cloud is the later option if relational data appears.

## What the code does today (PR #1)

| Backend | Serving snapshots | Preferences |
| --- | --- | --- |
| `gcp-go` | GCS bucket (`GCS_BUCKET`, default `hcd-serving`) | `prefs/<sub>.json` in the same GCS bucket. Firestore client not wired ([`store.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/go-gcp/internal/store/store.go)) |
| `aws-python` | S3 bucket (`S3_BUCKET`, default `hcd-serving`) | Written to `prefs/<sub>.json` in S3 **and** to DynamoDB table `hcd-prefs` (key `user_sub`, attribute `doc`) when `AWS_ENDPOINT_URL_DYNAMODB` is set; reads prefer DynamoDB ([`store.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/python-aws/src/dashboard_api/store.py)) |
| `azure-dotnet` | Blob container (`BLOB_CONTAINER`, default `hcd-serving`) via `AZURE_STORAGE_CONNECTION` | `prefs/<sub>.json` in the same container. Cosmos DB client not wired ([`Store.cs`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure/Store.cs)) |

With no store endpoint configured, every backend serves fixtures from memory. Note that this is also what happens with no endpoint in the cloud today: the design says the SDKs fall back to the real service and workload identity when the endpoint variables are absent, but in PR #1 the Go and Python store clients are only created when an endpoint is set, and real-cloud authentication (service account, task role, managed identity) is planned. The sync transport today is the object store, not the KV table: `hcd-sync` merges the `prefs/<sub>.json` objects.

## Field-level merge (decision D-3)

Writes are allowed in all three clouds; conflicts are resolved by a field-level merge, not last-write-wins. The same rules are implemented three times and checked against shared vectors in [`contract/fixtures/merge/vectors.json`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/contract/fixtures/merge/vectors.json):

- Go: [`libs/merge/merge.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/libs/merge/merge.go) (used by the Go backend and `hcd-sync`)
- Python: [`merge.py`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/python-aws/src/dashboard_api/merge.py)
- .NET: [`Merge.cs`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/backends/dotnet-azure/Merge.cs)

Rules:

- **Scalar fields** (theme, time zone, up/down palette, chart period, per-ticker chart settings) each carry a hybrid logical clock stamp `{wall_ms, counter, origin}`. Per field, the higher stamp wins (compare wall_ms, then counter, then origin), so a theme change made through Azure and a ticker change made through GCP both survive.
- **Watchlist tickers and pins** are OR-sets: every add has a unique tag, removes record the tags they saw, so concurrent adds in two clouds are both kept.
- **Limits** are enforced after merging, deterministically: 25 tickers and 6 pins, oldest adds dropped, so every cloud trims the same way.
- **Clock skew:** stamps more than 5 minutes in the future are rejected.
- **API projection:** clients see a plain document (`tickers`, `pinned`, `display`, `chart_settings`, `version`, `updated_at`); `PUT /api/v1/prefs` with a stale `version` returns 409.

## hcd-sync

Code: [`sync/cmd/hcd-sync/main.go`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/sync/cmd/hcd-sync/main.go), [`sync/internal/engine`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/sync/internal/engine), [`sync/internal/bucket`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d/sync/internal/bucket).

```mermaid
flowchart LR
  subgraph Mac mini
    S[hcd-sync<br/>poll every 30 s]
  end
  S -- "list prefs/, get" --> G[(GCS)]
  S -- "list prefs/, get" --> A[(S3)]
  S -- "list prefs/, get" --> Z[(Azure Blob)]
  S -- "put merged doc where it differs" --> G
  S -- put --> A
  S -- put --> Z
```

One pass: list `prefs/` in each configured store, load every document, merge all copies of each `sub` with the shared library, and write the merged document back **only to stores whose copy differs** (canonical-form comparison). A second pass with no new writes does nothing, which suppresses echo of its own writes. Stores are selected by environment (`GCS_EMULATOR_HOST`, `S3_ENDPOINT`, `AZURE_BLOB_ENDPOINT` plus bucket/container and credentials); a store with no endpoint is skipped. The S3 and Azure clients sign requests themselves (SigV4, Shared Key) with no SDK dependency. Flags: `-once`, `-interval` (default 30 s); `HCD_SYNC_ONCE=1` also runs a single pass.

It runs on the Mac under launchd ([`sync/launchd/com.ram.hcd-sync.plist`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/sync/launchd/com.ram.hcd-sync.plist), `StartInterval` 30 s), not in a cloud, to avoid a cloud bill. launchd is preferred over a container because it can read the macOS Keychain.

### Design items not yet in code

- Scope beyond preferences: mirroring `serving/` and `reference/` objects with `x-hcd-origin` / `x-hcd-version` metadata.
- Event-driven change detection with a cursor in local SQLite (S3 events to SQS, DynamoDB Streams, Pub/Sub pull, Firestore listeners, Blob change feed, Cosmos change feed). Today it polls by listing, which the design calls the right first version.
- Tombstones for deletes with a 30-day purge, daily full reconcile, cloud profile with one least-privilege identity per cloud stored in the Keychain. [`sync/config.example.yaml`](https://github.com/ram290476/hybrid-cloud-dashboard/blob/cursor/hybrid-cloud-v2-4a4d/sync/config.example.yaml) shows the intended profile shape but the binary reads only environment variables.
- Firestore, Cosmos DB, and DynamoDB as sync sources (today Python's DynamoDB copy is not read by `hcd-sync`, so after a sync the Python backend can still return its older DynamoDB copy).

## Tradeoffs (from the design)

- **Mac off or asleep:** nothing mirrors and the clouds diverge until hcd-sync catches up. Responses carry `x-data-version`, which the facade logs; the controller could lower the weight of a stale backend.
- **Read-your-writes:** until sync runs, a user could read an older copy from another cloud. The design pins `/api/v1/prefs` to one backend per user by hashing the JWT `sub` (see the affinity gap noted on [[Traffic Facade and Routing Policies]]).
- **Egress:** every mirrored byte is cloud egress; the mirrored data is megabytes per day, far inside the free allowances. Never mirror the Parquet lake.
- **Credentials on the Mac:** one dedicated identity per cloud limited to the synced prefixes and tables, in the Keychain, FileVault on, 90-day rotation.
- **Later fallback** if the Mac being off is a problem: run the same binary on a schedule from GitHub Actions with OIDC, with a lease object so only one instance runs.
