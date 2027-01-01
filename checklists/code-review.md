# Review checklist

Start at the user's entry point. Follow a realistic value into storage or an external effect, and follow errors back to the caller. Report only findings supported by evidence.

- [ ] What changed for an existing consumer? Check defaults, serialized fields, pagination, ordering, nulls, dates, currencies and error responses.
- [ ] Does each read and write enforce identity, tenant, permission and ownership? Can logs, exports or live updates reach unintended recipients?
- [ ] Which writes must commit together? What remains after a timeout, cancellation or process restart? Can two callers both pass a check before the write?
- [ ] Does a retry repeat an external effect? Is a conflict distinguishable from an accepted duplicate? Are missing and late events recoverable?
- [ ] Is the cost bounded for realistic inputs? Look for repeated round trips, unbounded results, resource leaks and work that blocks unrelated requests.
- [ ] For every explicit or implicit multi-table read, check [5× growth](../references/database/query-growth.md). Can sibling joins multiply rows or inflate totals? Would narrower projection, pre-aggregation, split reads or bounded staging justify their tradeoffs? Separate estimates from observed findings.
- [ ] Would the tests fail for the actual defect? Include the triggering condition and expected observable outcome, not just a method call.
- [ ] Is the rule understandable without guessing what a number, flag or helper means? Is new complexity justified by the task?
- [ ] When behavior differs across systems, separate severity from confidence. Provide [risks of both choices](../references/quality/code-review.md#business-impact-and-risk-reporting), the decision needed, a follow-up draft for the relevant role and checks after approval.

Use [severity and finding format](../references/quality/code-review.md). Give location, evidence, effect, concrete example, smallest correction and verification. If a fact is unknown, ask for it instead of reporting a speculative bug. Review alone does not authorize edits.
