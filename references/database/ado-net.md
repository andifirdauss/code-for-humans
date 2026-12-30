# ADO.NET: control the reader and connection lifetime

ADO.NET exposes database connections, commands and readers through a provider. A reader is like a clerk handing over one ledger entry at a time: little desk space is needed, but the clerk stays occupied until released. Use it for explicit streaming or provider-specific behavior. Keep the existing mapper for routine row mapping.

Identify the target framework and concrete provider in the project. Apply [the library guide](../library.md) to the provider's compatibility, installation and license separately from the runtime. Reuse the configured connection source and a least-privileged account. Never log connection strings or exported records.

For a 50,000-row invoice export, open the connection just before use. Create a command with explicit columns in stable order, bind the authorized tenant and date range with matching parameter types, and apply the project's timeout. Attach any caller-owned local transaction to the command.

Use `ExecuteReader` and advance with `Read`. Check `IsDBNull` before reading a nullable payment date. Write each record to a bounded output stream instead of accumulating a second copy in memory. Dispose the reader, command and any owned connection on success, cancellation or failure. A slow destination can monopolize a pooled connection; consider bounded pages if the consistency contract permits.

Check that unpaid invoice 901 exports a blank date. Interrupt the destination after 200 rows: no partial file should be marked complete, and another operation should acquire the released connection.

Official references: [readers](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/retrieving-data-using-a-datareader), [parameters](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/configuring-parameters-and-parameter-data-types).
