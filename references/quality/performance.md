# Find where the time goes

Start with the slow operation as reported. Use an existing trace, query log or profile to separate waiting for a dependency from work in the application. Name the measure that matters to the caller and the workload behind it. A faster helper doesn't help if the request is waiting for the database.

**Example.** A trace for the latest 50 orders shows one page query and 50 separate line-item queries. Together the line-item calls take 420 ms of a 510 ms request. If the page only displays totals, fetch totals grouped by the authorized page's order IDs in one additional query. Preserve the existing currency and cancellation rules. Keep pagination on orders: joining all lines before taking 50 rows could return only part of the first few orders.

**Compare like with like.** Use the same data, page, concurrency and cache conditions before and after. Record repeated request times, database calls and rows read. Expect two calls for a populated page, not a promise of 420 ms saved. Check that order 1001 with three lines appears once, an empty order still shows zero and the next page starts at the same ID.

If fewer calls now scan the entire history, inspect the query plan before accepting the trade. Don't add a cache without evidence of repeated reads and a rule for stale totals.
