# Decisions that look tidy but change behavior

Use the smallest counterexample that distinguishes a safe change from an attractive shortcut. Don't turn this list into automatic refactoring rules.

| Tempting shortcut | What breaks | Better decision and check |
| --- | --- | --- |
| Replace missing numbers with zero everywhere | An ungraded student appears to have failed. | Preserve missing grades. Compare no grades, one zero and scores 0 and 80. |
| Move a permission check after a cache lookup and early return | A warm cache can serve another tenant's invoice 42. | Authorize every read and scope cached entries. Warm the cache as A, then request as B. |
| Catch every error and return an empty list | An outage looks like no orders and may trigger a replacement order. | Preserve the distinction between a successful empty result and a failed request. Test both. |
| Retry every failed payment with a fresh identity | A lost confirmation becomes a second debit. | Reconcile the existing operation first. Simulate a timeout after acceptance. |
| Add a repository, factory and mediator for a single local calculation | A threshold change now spans several files with no independent behavior. | Keep the rule near its caller. Extract it only when another real path needs the same policy. |
| Merge identical formulas without checking who owns them | A new tax policy changes a discount with the same percentage. | Vary the two rules independently in a test before coupling them. |
| Replace a legacy screen's framework to fix one event handler | Existing keyboard behavior, validation and deployment assumptions change. | Repair the handler within the installed stack. Exercise submit, retry and keyboard navigation. |
| Broadcast a whole order and hide private fields in the browser | All connected recipients already received the data. | Select authorized recipients and minimum fields on the server. Inspect the unauthorized client's received messages. |
| Add a region to every statement | The business rule is buried under repeated prose. | Group a single decision, update the example and separate unrelated effects first. |

**Review exercise:** an order search returns `[]` both on success with zero matches and on a database timeout. A reviewer should identify the exact failure boundary, name the misleading empty state, and request a check for both outcomes. Replacing the return value with a new exception shape without checking existing clients is another silent change.
