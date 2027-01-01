# Will this query still work with 5× the data?

Run this design check **whenever writing, changing or reviewing a multi-table read**, including SQL, LINQ, ORM navigations, inferred joins, reporting queries and application-side joins. Apply it to other potentially unbounded reads as well. No fixed number of tables means “slow”: four unique lookups can cost less than two unbounded collections.

## 1. Define the result before choosing a strategy

- What does one output row represent: an order, a line, a pair of detail records or a summary? What must stay identical: tenant, permissions, parent selection, order, totals, nulls, duplicates, consistency and page boundaries?
- Record the database, driver, framework and versions. Inspect the generated SQL and commands actually sent, not just the query expression. For each edge note join keys, enforced uniqueness, optional records and whether it is one-to-one, many-to-one, one-to-many or many-to-many. Identify child filters that could silently drop an empty parent.
- Estimate the **selected** parents, child counts per parent (typical, upper tail and hottest key), width of repeated columns, filter selectivity and relevant indexes. Check keys within a tenant, not just globally. When counts are unavailable, label a scenario as an assumption and say what to measure.

## 2. Compare today's distribution with plausible 5× growth

Run two separate scenarios: **five times the stored parents** at the same page size and **five times the children per selected parent**. Include skew: one customer may grow much faster than the average. Do not multiply every dimension by five and call it a single 5× forecast. Only combine them as an explicitly labeled stress case. A fixed page bounds returned parents, not necessarily scanned rows, sort work or child counts. Traffic growth is a separate concurrency test.

Example: each order has two independent collections, lines and payments. For sibling left joins on the order key, count `max(1, lines) × max(1, payments)` per order and sum across orders. Multiplying unrelated averages can hide a hot key. For a nested chain, count actual matches down each branch instead. A unique reference does not create the same product.

| Illustrative workload | Selected parents | Lines and payments per parent | Joined rows | Rows from three separate reads |
| --- | ---: | --- | ---: | ---: |
| Today, all selected | 20 | 4 and 2 | 160 | 140 |
| 5× parents, same detail counts, unpaged | 100 | 4 and 2 | 800 | 700 |
| 5× parents stored, still a page of 20 | 20 | 4 and 2 | 160 | 140 |
| 5× lines only | 20 | 20 and 2 | 800 | 460 |
| Both detail tables grow 5×, fixed parents | 20 | 20 and 10 | 4,000 | 620 |

The final case transfers 25 times as many joined rows as today. These are **row counts, not timings**. Separate reads here mean one row per parent, line and payment, not one request per parent. The difference in bytes depends on column width. In a summary, summing line values after this join counts each line once per payment. Fix the grain before tuning speed. `SUM(DISTINCT amount)` would incorrectly merge two legitimate lines with the same amount.

## 3. Choose the simplest shape that preserves the contract

| If the caller needs… | Try first | Compare or reject when… |
| --- | --- | --- |
| A few scalar columns and unique lookups | Keep one parameterized join. Scope, project and filter on the server. | Inspect scans, sorts, estimates and index alignment with actual predicates before proposing an index. Include write cost. |
| An existence flag, count or total | Use existence checks or aggregate each child by the full parent key before combining. | Preserve absent children and the contractual difference between null and zero. Avoid aggregating unrelated tenants or the entire history for one page. |
| A stable page of parents with details | Apply eligibility and ordering to parents first, with a unique tie-breaker. Fetch only details for those keys. | If filtering or ordering depends on a child, compute that criterion before paging. Don't page multiplied rows. |
| Several full sibling collections | Compare one join with a supported split loader or bounded bulk reads. Group children by the full parent key. | Count round trips, memory and consistency costs. Never trade one join for a query per parent (N+1). |
| A reusable intermediate result | Name a composable query or use a derived table or CTE for clarity. For repeated expensive work compare staged results. | A named query variable or CTE is not proof that computation is cached. Inspect execution and materialization. |
| A small, already bounded key set | Store just the authorized page keys temporarily, fetch matching children in bounded batches, and reassemble in original order. | Respect parameter limits, empty keys, tenant scope and memory. Don't move unbounded tables into application memory to join them. |
| A large intermediate set reused several times | Evaluate a database-side temporary table or engine-supported table variable with appropriate keys. | Verify provider support, estimates, statistics, indexes, connection scope, pooling, cleanup, permissions and temp I/O. Include setup and population in the comparison. |

A *temporary variable* can mean three different things: a deferred query expression, an in-memory result, or server-side staged rows. Say which you mean, **when it executes** and how large it can become. A scalar variable cannot stand in for an arbitrary table. A CTE may help readability without changing cost. Don't add a temp table just because a query looks long.

## 4. EF Core example: split only when it fits

This is a candidate for a relational EF Core provider with split-query support. The caller needs both complete collections, not just counts. Assume a tenant-scoped model with correctly mapped child keys, a validated tenant and a page of at most 20 orders. `recentOrders` is a composed query, not a list of keys in memory.

```csharp
#region Load recent orders with their lines and payments
// Purpose           : Bound the parent page and avoid multiplying sibling collections.
// Result            : Up to 20 orders, each with all of its lines and payments.
// Parameters        : tenantId = the validated tenant that owns the orders.
// Example           : An order with 20 lines and 10 payments has 200 joined pairs.
// Daily Explanation : File the receipt once, then attach separate lists of
//                     items and payments instead of printing every possible pair.
var recentOrders = db.Orders
    // Keep other tenants' orders out of the page.
    .Where(order => order.TenantId == tenantId)
    // Show the newest first; the ID makes same-date ordering unique for paging.
    .OrderByDescending(order => order.OrderDate)
    .ThenByDescending(order => order.Id)
    // Bound the parents before any child rows are loaded.
    .Take(20);

var orders = await recentOrders
    // The caller needs both complete collections.
    .Include(order => order.Lines)
    .Include(order => order.Payments)
    // Load them separately so lines and payments don't multiply each other.
    .AsSplitQuery()
    .ToListAsync(cancellationToken);
#endregion
```

`AsSplitQuery()` targets related collection loading. Don't prescribe it for arbitrary explicit LINQ joins, scalar projections, in-memory LINQ, older EF variants or unrelated ORMs. Check the installed provider's generated commands. Compare against the equivalent single-query shape; don't change global loading policy for one screen. Use fully unique ordering when paging, particularly with split queries before EF Core 10. Multiple reads can observe different states, buffer earlier results, repeat reference joins and pay additional network latency. Where one consistent snapshot matters, assess supported isolation and cost or keep a single suitable statement.

**Other frameworks:** look for the installed ORM's batched eager loading or prefetch mechanism. Otherwise select the bounded parent page once, collect its keys, fetch each child type for the key set and group locally. If no parents qualify, skip child reads. Check generated statements, query limits and consistency rather than assuming a similarly named API behaves like EF Core.

## 5. Verify and report the decision

1. In an isolated representative environment, compare the same parameters, database version, realistic indexes, statistics, connection latency and cache conditions. Capture the plan and actual command count. Inspect estimated versus actual rows, reads, repeated scans, sorts, spills, returned bytes, app memory and end-to-end latency. Use enough samples for percentiles before reporting p95. Never stress production without authorization.
2. Check result equivalence: ordered parent IDs, tenant boundaries, zero and many children, tied sort values, identical line amounts, totals, empty pages and updates between reads. Measure setup and assembly as well as database time. Compare against the project's latency and memory budget, not a universal threshold.
3. Return a short **5× assessment** with the baseline and assumed growth, predicted bottleneck, option chosen and why, evidence and remaining uncertainty. If measurements are missing, say **estimated, not measured** and identify the next check. Don't declare a slowdown, improvement or capacity guarantee from row counts alone.

Example: “20 orders with 4 lines and 2 payments produce 160 pairs. At 20 lines and 10 payments that becomes 4,000. The summary needs totals only, so aggregate each child first. Estimated, not measured. Compare plans, totals and end-to-end latency on the target provider before rollout.”

See [query plans](query-optimization.md), [transactions](transactions.md), [Entity Framework](entity-framework.md), and Microsoft's [single versus split queries](https://learn.microsoft.com/en-us/ef/core/querying/single-split-queries).
