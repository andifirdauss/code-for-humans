# Validation at the right boundary

Read the request model, current validation response and domain operation together. Check which failures the framework already reports before adding another validator. Accept only fields callers may set. Keep omitted, null and zero distinct when an update treats them differently. A client-side check improves feedback but cannot enforce a server rule.

For example, an order line accepts a whole-number quantity from 1 to 50. On order 1001, the second line requests 0. Reject the entire submission before reserving stock. Return the existing field-error shape, such as a 400 with `lines[1].quantity` and “Enter a quantity from 1 to 50.” Keep the field path and index convention the caller expects. Don't echo the full payload.

A quantity of 4 is structurally valid even if only 3 remain. Availability is a changing business condition. Enforce it in the reservation operation with an atomic stock check, not just a read during request validation. Report the established stock conflict, not “invalid number.” Reuse the rule for imports and other writers.

Verify missing, fractional, 0 and 51 fail without writes; 1 and 50 pass with sufficient stock. Submit two simultaneous requests for 2 units against 3 available. Only one should reserve stock, leaving 1, with no partial order from the rejected request.

[Model validation](https://learn.microsoft.com/en-us/aspnet/core/mvc/models/validation)
