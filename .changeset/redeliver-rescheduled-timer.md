---
'@tanstack/workflow-runtime': patch
'@tanstack/workflow-store-cloudflare-d1': patch
'@tanstack/workflow-store-drizzle-postgres': patch
---

Deliver a timer again when it is scheduled again. If a worker stopped after a timer delivery and before the run recorded the wake-up, recovery paused the run on the same timer, and every later delivery returned `duplicate`, so a `sleepUntil` or fixed-deadline wait never woke. `scheduleTimer` now clears the delivery record for its signal ID.
