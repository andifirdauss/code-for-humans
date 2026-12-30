# REST API contracts

Read a neighboring endpoint, its published schema and a real caller together. Record the method, version selector, status codes, headers, field names, units, nulls and error shape the caller relies on. Return a resource representation, not a database row with internal fields. Keep the existing route, header or media-type version convention; don't introduce versioning for a compatible addition.

Suppose `GET /api/v1/customers/7/orders?limit=2` returns `items` and `nextCursor`. Three visible orders share a timestamp. Sort newest first, then by decreasing ID: return 103 and 102, then 101. Apply customer and access filters before paging. For cursor paging, resume strictly after the last timestamp **and ID** in that ordering. Validate the cursor against the filters, cap the page size and fetch one extra row to detect another page. A timestamp alone can skip 101. Keep offset paging when callers need numbered pages and shifting results are acceptable.

Check both pages and the final null cursor. A known customer with no orders gets 200 and an empty list, not a missing-customer 404. For immediate creation, verify 201 and a `Location` that retrieves the new order; a 204 must have no body. Changing `total` from dollars to cents breaks existing clients even if the type stays numeric. Keep v1 units and agree on a migration before changing them.

[HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110) · [API design](https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design)
