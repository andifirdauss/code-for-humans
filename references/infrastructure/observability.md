# Finding where a request spends its time

Start with the service objective, current dashboards and a recently slow operation. Metrics show the length of the queue; a trace follows one ticket through each desk. Use logs for the specific failure. Don't introduce a second monitoring stack to add one missing measurement.

**Example.** Checkout's 95th percentile rose from 400 ms to 1.8 seconds. Compare request volume, error rate and a latency histogram by route template and outcome over the same interval. Check that buckets distinguish those durations. Never label metrics with order IDs, raw URLs or trace IDs: each distinct combination creates another time series.

With **OpenTelemetry**, inspect existing automatic instrumentation, service names, sampling and exporter destination. Add spans only for missing boundaries. Propagate trace context through HTTP headers and message metadata. Follow a slow sampled checkout: if 1.4 seconds belong to a carrier call, inspect its attempts before tuning database queries. Keep secrets out of attributes and baggage.

Use **readiness** to decide whether this instance can serve traffic and **liveness** to detect a stuck process. Bound probe cost. Don't restart every replica because an optional carrier is unavailable.

**Verify.** Inject carrier delay in an isolated environment. Check the histogram shift and corresponding child span without duplicate measurements. Disable a required local startup resource: readiness should fail while the responsive process remains live.

[OpenTelemetry propagation](https://opentelemetry.io/docs/concepts/context-propagation/) · [Metric practices](https://opentelemetry.io/docs/languages/dotnet/metrics/best-practices/) · [ASP.NET Core health checks](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks)
