# Authorization: deciding who may act

Find the existing access policy and the query that loads the resource. Describe the rule in terms of actor, action, object and tenant. A **role** groups people, a **permission** allows an operation, and a **policy** combines requirements. **Ownership** is a relationship to a particular record. A role alone rarely establishes that relationship.

Suppose a clerk may cancel only their own draft invoices. Clerk 42 has `invoice.cancel` in tenant 7. Invoice 1001 belongs to clerk 42, invoice 1002 to clerk 51. Both are drafts. The same permission must allow 1001 and deny 1002.

Use the authenticated identity and verified tenant membership, not owner or tenant IDs supplied in the request body. Scope the lookup to that tenant. Check permission, ownership and draft state on the server. If these fields can change, enforce them again in the write condition or use the project's concurrency check. Never rely on a hidden button. Apply the same rule to bulk operations; reuse the project's policy rather than inventing a role hierarchy.

Verify a permitted cancellation changes only 1001. For 1002, expect 403 or the project's intentional 404 concealment response, with no cancellation event. Repeat with another tenant and a user lacking the permission. A draft finalized between read and write must remain finalized.

[Resource-based authorization](https://learn.microsoft.com/en-us/aspnet/core/security/authorization/resourcebased)
