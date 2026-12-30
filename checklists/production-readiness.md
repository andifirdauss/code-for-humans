# Production readiness

Apply this to release decisions, not every code change. For each relevant gate record the evidence, owner and **ready**, **blocked** or **not applicable** with a reason. Unknown is not ready. A checklist is not permission to deploy.

| Gate | Evidence to request | Stop condition |
| --- | --- | --- |
| Artifact and configuration | Tested revision, intended environment, verified settings and secret references | Untested build or missing required configuration |
| Compatibility | Old and new clients, workers, schema and payloads work during rollout | A running consumer cannot read new writes |
| Recovery | Rehearsed rollback or forward repair, backup restore and reconciliation owner | Irreversible write without verified recovery |
| Access and privacy | Least privilege, tenant checks, sanitized diagnostics and retention | Cross-tenant access or exposed secrets |
| Reliability | Duplicate, delayed, failed and interrupted work checked at expected load | Unsafe retry or unrecoverable pending work |
| Query growth | [1× and 5×](../references/database/query-growth.md) results for critical multi-table reads with representative skew | Wrong totals, timeouts or memory above the agreed budget |
| Operations | Baseline, monitored business metric, alert threshold, on-call owner and stop action | No way to identify or contain a regression |
| Rollout | Small initial audience, explicit expansion criteria and a smoke check | Failing health signal or mismatched business totals |

**Example:** a new payout worker reports healthy but settled totals disagree with the ledger. Pause expansion and new payouts, preserve event IDs, reconcile pending transfers with the provider, then resume only after totals match and the owner accepts the evidence. Reverting the binary alone cannot undo a payout.
