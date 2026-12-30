# Dapper: map an explicit query to a result

Dapper maps SQL results to .NET objects, like copying labeled columns from a ledger onto a report. It doesn't decide which rows belong on the report. Prefer it where the project already owns carefully tuned SQL. Keep an existing Entity Framework projection if it produces the same query; use a direct reader for unusual streaming requirements.

Check [the library guide](../library.md) for Dapper and the separate ADO.NET provider, including both licenses. Reuse the configured connection factory and secret source. No second connection is needed inside a caller's transaction.

For a SQL Server statement listing customer 7's unpaid invoices, select invoice ID, due date and outstanding amount. Alias calculated columns to the result type's property names. Bind `@CustomerId` and the authorized tenant as parameters. Map the rows with `Query<InvoiceSummary>`. When using `CommandDefinition`, pass the caller's transaction, timeout and cancellation token on the same connection. Don't dispose a borrowed connection.

A bounded page is suitable for buffering. For a large export, account for how long unbuffered enumeration occupies the connection. Never return a deferred sequence after its connection closes.

Test invoice 901 with 125.50 outstanding, a paid invoice and another tenant's invoice. Expect only 901 and exactly 125.50. A mismatched alias can leave a writable numeric property at zero; checking row count alone misses it.

Official references: [Dapper usage and releases](https://github.com/DapperLib/Dapper), [package metadata](https://www.nuget.org/packages/Dapper).
