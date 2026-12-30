# Error handling across a request

Start with what the caller can do next. Inspect the endpoint's error contract, global exception handler and logging policy. Return expected outcomes through the project's normal result path. Catch an exception locally only to recover, release resources not covered by disposal, or translate a specific failure whose meaning is known there. If propagating the same C# exception, use `throw;` to preserve its stack.

For example, order 1001 is already shipped when a cancellation arrives. If the API uses Problem Details, return 409 with the established problem type, safe explanation and trace ID. A client should be able to recognize the conflict without parsing prose. A storage failure is not evidence that the order shipped or disappeared. Let the central handler record the unexpected exception once and return the agreed 5xx response without stack traces, SQL, credentials or request bodies.

Don't retry a write just because its response was lost. If the commit may have succeeded, reconcile against the operation ID or use the existing idempotency mechanism. Handle caller cancellation separately from an outage.

Exercise the shipped-order case and a storage failure before commit. Check the distinct statuses, stable error fields, unchanged order and absence of a cancellation event. Use the returned trace ID to locate the corresponding internal failure without exposing its details to the client.

[API error handling](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/error-handling-api) · [Problem Details](https://www.rfc-editor.org/rfc/rfc9457)
