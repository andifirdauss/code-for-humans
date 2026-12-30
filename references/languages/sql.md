# SQL: one row per customer order

Identify the engine and version from deployment settings, migrations and the calling driver. Match that combination for quoting, pagination, date arithmetic and binding. Native examples include SQL Server `@CustomerId`, PostgreSQL `$1`, Oracle `:CustomerId`, MySQL prepared statements `?` and SQLite `:CustomerId`. Drivers may translate markers. Check name versus position and bind values with the column's type. Map sort choices to approved expressions; never splice input into SQL.

```sql
-- SQL Server
-- #region Customer orders
-- Purpose: Get one customer's orders, newest first.
-- Example: CustomerId 7 returns Andi's orders, latest on top.
-- Daily Explanation: Look through one person's shopping receipts, newest first.
SELECT orders.OrderId,
       orders.OrderDate,
       customers.CustomerName
FROM Orders AS orders
INNER JOIN Customers AS customers
    ON customers.CustomerId = orders.CustomerId
WHERE orders.CustomerId = @CustomerId
ORDER BY orders.OrderDate DESC, orders.OrderId DESC;
-- #endregion
```

This assumes a globally unique customer key and an authorized customer selection. For tenant-local keys, include the tenant in both the join and the access filter. Use explicit columns, descriptive aliases and one clause per line. Keep ordering in the outer query.

If totals are needed, a common table expression (CTE) can group lines by order before joining. A direct join repeats orders; `DISTINCT` can hide that mistake. Skip the CTE for the simple lookup above.

With equal dates, expect 1002 before 1001, no orders for customer 8 in customer 7's result, and no rows for an empty history. For more joins, use [the 5× query check](../database/query-growth.md).
