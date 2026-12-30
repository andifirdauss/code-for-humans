# Database design: decide what one row means

Trace a real write, its reports and the latest schema migration. Ask which facts may change independently and which must survive a correction or deletion. Normalize around those facts, not around the shape of a request.

Order 1001 sells two units of product 42 at 12.50 each. The catalog later changes to 15.00. The current price belongs to the product; the price charged belongs to the order line. Recomputing old receipts from today's catalog would turn 25.00 into 30.00.

- Keep one order header per order, with a required foreign key to its customer. Follow the existing retention rule; don't cascade a customer deletion into receipts by accident.
- Model the many-to-many relationship between orders and products with lines. Use `(OrderId, LineNumber)` as the primary key, or enforce it as unique alongside an existing surrogate key. Reference both parents. The same product can appear twice at different discounts.
- Require quantity and charged price. For sales without returns, enforce positive quantity and nonnegative price with check constraints. Match the project's exact monetary precision and currency rules.

The line key supports lookup by order. Consider another index starting with product only if reverse lookups justify its write cost.

Verify that duplicate line numbers, missing products and zero quantities fail, a second discounted line succeeds, and a catalog edit leaves the original receipt unchanged.
