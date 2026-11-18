# Local Development

How the Hybrid Cloud Dashboard is built, run, and tested on Ram's Mac mini (Apple silicon, 24 GB RAM, OrbStack with about 12 GB for containers). Nothing here touches a real cloud account.

| Page | What it covers |
| --- | --- |
| [[Local Tools]] | Every tool installed on the Mac (Oct 9, 2026), what it is for here, how to check its version |
| [[Running Locally]] | The two run modes: `make demo` (processes) and `make cluster-up` + `tilt up` (kind) |
| [[Local Ports]] | Host, in-cluster, and dependency ports, and the 8080/8081 host reservation |
| [[Mock Cloud Environments]] | The six emulators that stand in for S3, DynamoDB, GCS, Firestore, Blob, and Cosmos DB, plus what is stubbed |
| [[Testing Scenarios]] | Backend alone, all three behind the facade, routing policies, blue/green, outages, sync, `make test` |
| [[Troubleshooting]] | Common problems, every Oct 11 bug fix, and open issues #51-#53 |

Everything on these pages was checked against branch [`cursor/hybrid-cloud-v2-4a4d`](https://github.com/ram290476/hybrid-cloud-dashboard/tree/cursor/hybrid-cloud-v2-4a4d) (latest `e37e494`, 21 Oct 2026, including the Oct 11 Mac-test bug fixes and the PR #50/#55 UI syncs). Where the setup plan or architecture document describes something the code does not have yet, the page says **planned**.

Quick reference:

| Want | Command |
| --- | --- |
| Whole stack as processes, no cluster | `make demo`, then open http://127.0.0.1:8080/hybrid.html |
| Whole stack in kind | `make cluster-up`, `tilt up`, `make pf-emulators`, `make pf-gateway`, `make local-seed` (seed **after** Tilt), then http://127.0.0.1/ and `/hybrid.html` (port 80 via kind; `make pf-gateway` on 8088 is the fallback). Ports: [[Local Ports]] |
| Rebuild after a fix | `git pull --ff-only`, then `tilt trigger <frontend\|facade\|dotnet-azure-blue\|python-aws-blue\|go-gcp-blue>` |
| Tilt / Grafana | http://localhost:10350 / http://localhost:3000 |
| Tear down kind | `make cluster-down` |
| All tests | `make test` |
| Terraform check | `make terraform-validate` |
| A dev JWT | `python3 scripts/dev_token.py` (or `make -s dev-token`) |
