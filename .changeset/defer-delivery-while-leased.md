---
'@tanstack/workflow-runtime': patch
'@tanstack/workflow-store-cloudflare-d1': patch
'@tanstack/workflow-store-drizzle-postgres': patch
---

Return `not-claimable` without consuming a signal, approval or timer delivery while another worker still holds the run. Before, a delivery that arrived after a run was saved as paused, and before its worker released the lease, was consumed but never resumed the run, and retries returned `duplicate`. Custom stores can return the new `not-claimable` result from `deliverSignal` and `deliverApproval`.
