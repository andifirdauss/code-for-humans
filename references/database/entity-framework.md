# Entity Framework: protect a tracked edit

Entity Framework maps database rows to objects. Think of a clerk marking changes on a working copy: knowing what changed locally doesn't establish that the original is still current.

Check whether the project uses EF6 or EF Core before choosing APIs. Follow [the library guide](../library.md) for the resolved runtime, database provider, tooling and their licenses. Reuse existing context registration, secret configuration and migration ownership. Don't introduce a second mapper for an ordinary edit or upgrade EF to follow an example.

**EF Core example.** Two operators load order 1001 at revision 4. Use a short-lived `DbContext` per operation, not a shared context across concurrent requests. Load the authorized order, change only permitted fields and save the tracked entity. Configure the revision as a concurrency token. If the application owns the revision, advance it on each write. Across requests, preserve the revision the operator actually saw as the original value; reloading the latest revision alone defeats the check.

After the first save reaches revision 5, verify the second raises `DbUpdateConcurrencyException`. Report the conflict and reload for review rather than silently overwriting the first edit. Check that an unauthorized tenant cannot load the row.

For a read-only list, project only required fields and inspect generated SQL with [the 5× query check](query-growth.md).

Official references: [EF Core concurrency](https://learn.microsoft.com/en-us/ef/core/saving/concurrency), [context lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/), [EF6](https://learn.microsoft.com/en-us/ef/ef6/).
