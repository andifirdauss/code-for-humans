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

## Business impact and risk reporting

Whenever a discrepancy appears, **report it before changing the disputed behavior**, even during implementation. Continue work that is safe without that decision. Stop an affected destructive action immediately. A confirmed technical mismatch is not proof of which rule the business wants. An approved code fix is not permission to rewrite history.

Keep the severity scale above. Record confidence separately: **Confirmed** (observed in the implementation or test), **Probable** (strong but incomplete evidence), or **Needs confirmation** (missing policy or contract). If impact is unproven, describe the risk conditionally rather than asserting an incident. Use one sentence for minor issues. For material findings provide a compact, ready-to-forward report in the conversation language:

| Field | What to provide |
| --- | --- |
| ID, module, category, status | A short reference, affected action and whether the decision is pending or approved. |
| Severity and confidence | Rank demonstrated impact. Distinguish what the evidence establishes from open questions. |
| Current vs expected | Cite the decisive path and a reproducible fictional input. State the confirmed rule or explicitly mark it unknown. |
| Risk if unchanged | Who is affected, when and how. Include downstream readers, reports and integrations where relevant. |
| Risk if changed | Compatibility, stored data, recalculation, in-flight documents and rollback implications. |
| Recommendation and decision | Smallest safe option, what must wait, and whether old records require a separate decision. |
| Follow-up and verification | Recommend roles, draft a concrete question, name the boundary tests and distinguish checks run from checks proposed. |

Route intent to Product or the business analyst (BA), approval rules to the process owner, amounts to Finance, stored corrections to the data owner and DBA, API contracts to both producer and consumer teams, access to Security, and regression checks to QA and the implementing developer. Suggest only relevant roles, not invented contacts. Draft the message, never send it automatically. Give exact evidence only to authorized readers; use a sanitized version for sharing.

### Example: one permit, two answers

**BR-01 · Permit renewal · Date boundary · Pending decision.** Medium for the demonstrated one-day discrepancy. Confirmed predicate difference, intended policy unconfirmed. In this fictional example, the form includes June 30 as the last day, but the export excludes that date. A June 30 inspection appears only on the form.

- **Keep:** users reconciling the export can miss a permit shown in the form.
- **Change:** including the day in the export may change previously issued totals. Excluding it in the form could reject an authorized inspection.
- **Next:** keep both paths unchanged pending a decision. Have the developer and QA check June 29, June 30 and July 1 on both paths after approval. Decide separately whether old reports need regeneration. These are proposed checks, not executed results.
- **Draft for Product / BA:** “For a permit ending June 30, should an inspection on June 30 qualify on both the form and the export? If yes, should the change affect only new exports or also previously issued ones?”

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
