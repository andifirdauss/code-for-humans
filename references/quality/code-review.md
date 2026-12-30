# Review behavior, not taste

Read the requested scope, then follow the changed path through its callers, data boundaries and tests. Compare the intended rule with the actual result. Don't modify files in a review-only task. Distinguish changes introduced here from existing issues. Use [the review checklist](../../checklists/code-review.md) to check blind spots, not as a list of mandatory findings.

## Rank by demonstrated impact

| Severity | Use when | Example |
| --- | --- | --- |
| Critical | A reachable path exposes sensitive data, loses durable data or produces incorrect financial effects. | A repeated settlement credits a customer twice. |
| High | A core workflow fails, a material rule is violated or access is granted without permission. | A requester can approve their own purchase despite separation of duties. |
| Medium | A specific condition leads to a limited failure or measurable degradation. | Equal timestamps cause a page to omit a shipment. |
| Low | A concrete maintenance hazard makes a future change error-prone. | Two copies of a tax threshold must always change together. |
| Suggestion | Optional improvement with no current defect. | A clearer name for an internal calculation. |

If several labels fit, choose the highest supported by the evidence. Don't upgrade severity based on imagined consequences. Missing context belongs under open questions, not findings. Lead with the most consequential issue and combine repeated symptoms of one root cause.

## Worked review

Fictional source, `Payments/Credit.cs` lines 41–43. Each call runs in its own transaction; the store enforces uniqueness only for the generated entry ID.

```text
41  if no entry exists for settlementId:
42      append a credit with a fresh entryId
43      increase the account balance by amount
```

**Critical · Payments/Credit.cs:41–43 · Concurrent deliveries can credit one settlement twice**

- **Evidence:** the absence check precedes the write. Both transactions can read an empty result; distinct generated IDs allow both inserts.
- **Impact and example:** two deliveries of S17 for 30 can add 60 to the balance instead of 30.
- **Correction:** atomically claim the unique settlement identity in its actual provider and tenant scope. Only the winner may apply the credit in the same transaction. Reject conflicting amounts for the same identity. Confirm schema-change approval before implementing.
- **Verification:** synchronize two deliveries just before the claim. Assert one entry and a balance increase of 30. Replay after commit, then test a different settlement for 30 to ensure legitimate payments are not dropped.

Use this format with actual paths and lines. If only a fragment is supplied, identify the fragment or symbol rather than inventing a path. State which checks ran. With no supported finding, say so and name residual gaps such as an unavailable database or an unverified external contract.
