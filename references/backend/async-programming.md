# Async work, cancellation and concurrency

Trace one operation from its caller to the slowest I/O. Await the project's asynchronous APIs all the way back to the caller. Blocking on `.Result` or `.Wait()` ties up a thread; wrapping synchronous I/O in `Task.Run` still occupies one. Keep a short in-memory calculation synchronous.

For example, a quote service must contact 12 carriers. Its provider agreement allows 3 in-flight calls per account. Use the existing account-wide limiter, not a separate limit of 3 per request. If several instances share that account, a per-process limit alone is insufficient. Start work only after obtaining capacity and release it on success, cancellation or failure. `Task.WhenAll` waits for tasks; it doesn't throttle tasks already started. Keep dependent steps sequential and never share a non-thread-safe session across concurrent operations.

Pass the caller's `CancellationToken` through waits and I/O. Link a separate deadline when the service has its own time budget. Cancellation is cooperative: stop scheduling work, await cleanup and distinguish a disconnected caller from a provider timeout. Cancellation cannot undo a committed booking. Use the stored booking ID to reconcile an uncertain outcome rather than booking again.

Run two quotes with controlled carrier delays. Check the combined peak stays at 3. Cancel one while queued; its pending calls should not start, and the other quote should finish without losing capacity.

[Task-based asynchronous programming](https://learn.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/consuming-the-task-based-asynchronous-pattern)
