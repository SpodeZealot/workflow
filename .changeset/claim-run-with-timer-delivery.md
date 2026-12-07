---
'@tanstack/workflow-runtime': patch
'@tanstack/workflow-store-cloudflare-d1': patch
'@tanstack/workflow-store-drizzle-postgres': patch
---

Claim the run in the same write as a timer delivery. Before, a worker that stopped or failed to claim the run right after a timer delivery left the run `queued` with no timer and no lease, so no sweep resumed it. `deliverSignal` takes an optional `claim`, and the in-memory, Postgres and D1 stores set the run `running` with that lease unless another owner holds it.
