# Query optimization: explain the extra work

Start with the slow operation's actual SQL, parameter types, call count and required result. Use sanitized traces. Separate time waiting for a connection or lock from time reading rows. An index cannot fix a query issued once per order; apply [the 5× query check](query-growth.md) before tuning one statement in isolation.

Suppose customer 7 needs the newest 20 orders. A plan estimates 12 matching rows but reads 80,000 matches and sorts them all. Compare estimated and observed row counts at the first divergence, not just the final limit. Check statistics, skew, implicit type conversions and repeated inner scans. An estimated plan is a prediction; collecting runtime statistics may execute the statement. Use a safe isolated workload, never replay a production write for diagnostics.

If the sort dominates, compare existing indexes with one beginning `(CustomerId, OrderDate DESC, OrderId DESC)`. Equality narrows the customer; the remaining keys match the requested order, including ties. A scan may still be cheaper for a report covering nearly every row. Avoid duplicating a suitable index or adding wide columns without evidence.

Compare the same ordered IDs, reads, sort spills and elapsed time for both a busy and a quiet customer. Measure insert cost too. Keep the change only if the workload improves without changing results.
