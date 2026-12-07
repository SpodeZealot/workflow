---
'@tanstack/workflow-runtime': patch
'@tanstack/workflow-store-cloudflare-d1': patch
'@tanstack/workflow-store-drizzle-postgres': patch
---

Save a sleeping run's timer in the same write as its paused state, so a worker that stops before scheduling the timer no longer leaves the run paused with nothing to wake it. `saveRunState` receives the wake-up as an optional `timer`. Custom stores keep working without it.
