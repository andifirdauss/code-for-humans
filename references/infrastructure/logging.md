# Writing logs someone can investigate safely

Start with a support question and an actual query in the project's log store. Check which fields the provider preserves, where request scopes end, and whether middleware already records exceptions. Keep working sinks and field names. Structured fields are the columns of a register: a teammate can filter one column without guessing the wording of a sentence.

**Example.** Why did shipment 842 not get a label? Use a stable event name such as `LabelPurchaseFailed`. Record shipment ID 842, carrier code, attempt 3, elapsed milliseconds and a safe failure category as separate values using a fixed message template. Carry a validated correlation ID from checkout into the queued message and restore it in the worker's logging scope. Keep the attempt ID distinct so retries are distinguishable.

Log the final failure once at the boundary that knows its business impact. Count routine retries instead of emitting the same stack trace at every layer. Don't enable verbose request capture to diagnose one carrier.

Allowlist fields before export. Redact authorization headers, signed URLs, addresses and any sensitive provider text, including exception details. Restrict sink access and retention.

**Verify.** Use a synthetic secret in a failing carrier response. Query by correlation ID across both services. Expect one terminal error with searchable fields and no secret in rendered messages, structured properties or exception output.

[.NET logging](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging/overview) · [Data redaction](https://learn.microsoft.com/en-us/dotnet/core/extensions/data-redaction)
