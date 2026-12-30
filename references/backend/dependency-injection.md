# Dependency injection and service lifetimes

Trace an existing feature from its registration in `Program.cs` to the constructors that consume it. Pass required collaborators explicitly. A calculator with no dependencies can stay a plain method; don't introduce an interface and a service lookup just to call it.

Choose a lifetime by asking who may share the instance:

- **Transient:** a new instance per resolution, such as a short-lived report builder with mutable working state.
- **Scoped:** one per scope, typically one HTTP request. An order writer and its audit writer can share the same scoped unit of work.
- **Singleton:** one per root provider. Use only when concurrent callers can safely share the instance and its dependencies.

For example, requests for tenants 7 and 9 must never share the current tenant. A singleton invoice exporter that captures a scoped tenant accessor can retain the wrong tenant. Keep the exporter scoped. If a long-lived worker runs exports, create and dispose a scope per job, resolve the exporter inside it, and supply the job's verified tenant explicitly.

Group related options, clients and services in one feature registration when they obscure `Program.cs`. Keep middleware order visible there. Don't build a second provider during registration.

Enable scope validation in development. Run two overlapping exports with distinct invoice IDs; check each file contains only its tenant's rows and both jobs release their resources.

[ASP.NET Core dependency injection](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection)
