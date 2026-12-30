# Keep the decision in view

Start at a caller. Describe the result in one sentence without mentioning classes or loops. If you need “and then”, separate the business decision from the effect that follows it. A short method with three unrelated responsibilities is still hard to change.

## Work through a refund

A paid order has a captured amount of 120 and a previous refund of 35. It has 85 left to refund. A request for 85 qualifies; 86 must fail **before** calling the provider. Reject zero and negative amounts under this policy. Keep the amount calculation independent of network calls. Recheck remaining credit under the project's concurrency policy when reserving it.

- Use a guard clause for an invalid request. Preserve which error wins when multiple checks fail. Don't bypass cleanup or an audit record when returning early.
- Keep a small calculation local if it has one straightforward use. Extract a named rule if the same policy must govern preview and submission. Two identical expressions for different policies need not share an implementation.
- Remove a forwarding layer only after checking callers, instrumentation and transaction ownership. A wrapper that enforces tenant scope is not empty work.

Check the boundary values above, verify rejected requests make no external call, and compare the receipt and audit trail for a successful refund. For counterexamples see [decisions to avoid](../../examples/anti-patterns/decisions.md).
