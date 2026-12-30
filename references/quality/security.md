# Protect each action and its data

Trace the request from the authenticated identity to the record it can change, then to the response, logs and any outgoing messages. Compare a nearby protected action with the project's access policy. Being signed in answers who made the request, not which orders they may cancel.

**Example.** Customer 7 owns order 1001. Customer 8 also has permission to cancel orders, but only their own. Derive the customer and tenant from verified server context, not fields in the request. Accept only the allowed cancellation fields. Scope the update by tenant, owner, order ID and cancellable state together, using parameters. A separate check followed by an unconditional update could cancel an order that shipped between the two steps.

Reuse the existing authorization and transaction boundaries. If nothing changed, don't issue a refund or send a cancellation. Follow the project's denial response without disclosing another customer's order details. Log a safe correlation ID and outcome, not credentials or whole requests.

**Check with isolated records.** Customer 8 gets the documented denial; order 1001 stays open and no message is queued. Customer 7 can cancel it once. Repeat the request and check that only one refund request exists. Also cover a shipped order owned by customer 7: ownership alone must not override the shipping rule.
