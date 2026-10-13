# Local Development

How the Hybrid Cloud Dashboard is built, run, and tested on Ram's Mac mini (Apple silicon, 24 GB RAM, OrbStack with about 12 GB for containers). Nothing here touches a real cloud account.

| Page | What it covers |
| --- | --- |
| [[Local Tools]] | Every tool installed on the Mac (Oct 9, 2026), what it is for here, how to check its version |
| [[Running Locally]] | The two run modes: `make demo` (processes) and `make cluster-up` + `tilt up` (kind) |
| [[Mock Cloud Environments]] | The six emulators that stand in for S3, DynamoDB, GCS, Firestore, Blob, and Cosmos DB, plus what is stubbed |
| [[Testing Scenarios]] | Backend alone, all three behind the facade, routing policies, blue/green, outages, sync, `make test` |
| [[Troubleshooting]] | Common problems and fixes |

Everything on these pages was checked against branch [`cursor/hybrid-cloud-v2-4a4d`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d) (draft PR #1). Where the setup plan or architecture document describes something the code does not have yet, the page says **planned**.

Quick reference:

| Want | Command |
| --- | --- |
| Whole stack as processes, no cluster | `make demo`, then open http://127.0.0.1:8080/hybrid.html |
| Whole stack in kind | `make cluster-up`, `make pf-emulators`, `make local-seed`, `tilt up` (details and caveats in [[Running Locally]]) |
| All tests | `make test` |
| Terraform check | `make terraform-validate` |
| A dev JWT | `python3 scripts/dev_token.py` (or `make -s dev-token`) |
