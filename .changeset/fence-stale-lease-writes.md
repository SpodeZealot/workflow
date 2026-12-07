---
'@tanstack/workflow-runtime': patch
'@tanstack/workflow-store-cloudflare-d1': patch
'@tanstack/workflow-store-drizzle-postgres': patch
---

Reject run state saves and event appends from a worker that no longer holds the run lease. A worker that stalls past its lease now fails with `RunLeaseLostError` instead of overwriting the run after another worker recovered it. Custom stores should honor the new optional `leaseOwner` on `saveRunState` and `appendEvents`.
