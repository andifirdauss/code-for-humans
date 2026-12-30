# Choose a boundary before a framework

Sketch one request from entry to the durable write and back. Mark who owns the business rule, who can change the data, and what needs to succeed together. Keep the existing architecture when the change fits it.

| Approach | Good fit | Cost to watch |
| --- | --- | --- |
| MVC | Form submission with request validation, a business decision and a rendered result. | A controller that also calculates prices, persists and sends email. |
| Vertical slice | One team owns the endpoint, use case, data access and tests for a feature. | Copies of a shared invariant drifting across slices. |
| Clean Architecture | Stable policies must run independently of volatile providers or transports. | Interfaces and mapping layers that only forward values. |
| Modular monolith | Billing and inventory need explicit ownership but share a deployment. | Cross-module table writes that bypass ownership. |

These choices can coexist. A module can expose MVC endpoints and organize its use cases by feature. Don't force a small application into a new layout to change a single rule.

**Example:** approving invoice 42 must reserve credit once. Keep that rule with billing, even if both a screen and an import can approve it. Connect both entry points to the same decision. Test a repeated import and an approval from the screen at the same time. If a proposed split introduces a network hop, explain how partial success would be recovered before recommending it.
