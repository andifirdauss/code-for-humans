# Scheduling work that survives interruptions

Find the worker host, replica count, job storage and deployment shutdown window. Ask what should happen if no worker is running at the scheduled time. An alarm tells someone to start; a ledger tells the next shift what remains.

- Keep short work inline if the caller needs its result. Use an existing **BackgroundService** loop for polling recoverable work. Create a scope per batch, honor cancellation and don't rely on process memory for pending work.
- **Hangfire** fits persisted queued jobs and retries. Check shared storage, running workers and stable recurring job IDs. Restrict dashboard access; pass IDs rather than private records as arguments.
- **Quartz.NET** fits calendar rules. Check the trigger's time zone, persistence and misfire policy: should a missed run fire late or be skipped?

**Example.** At 06:00 Europe/Paris, generate statements for the previous local business date. If the host was offline for two days, enumerate missing dates on recovery rather than assuming two scheduled invocations. Enforce uniqueness on account and statement date. Process 100 accounts per batch, recording completion with the saved statements. Stop taking batches when shutdown starts.

**Verify.** Start two workers, interrupt one after account 150, then resume. Expect one statement per eligible account and date, including the interrupted batch. Check the local run time across daylight-saving changes. Alert on the oldest unfinished date, not just failed attempts.

[Hosted services](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/host/hosted-services) · [Hangfire](https://docs.hangfire.io/en/latest/background-methods/performing-recurrent-tasks.html) · [Quartz.NET](https://www.quartz-scheduler.net/documentation/best-practices)
