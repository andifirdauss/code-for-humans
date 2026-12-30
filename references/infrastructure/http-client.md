# Setting HTTP deadlines and handling webhooks

Trace a call through the project's HTTP client, SDK and gateway. Identify which layer owns retries. Reuse existing client registrations, connection management and credential configuration. Restrict destinations to the intended provider; don't forward authorization to an arbitrary redirect.

**A slow quote.** Checkout allows 2 seconds for shipping. Give the read-only quote request at most two 800 ms attempts with up to 200 ms of jittered delay between them. Enforce the overall deadline through body reading and honor caller cancellation. Retry a transient 503 only if the remaining budget allows it. If the provider requests a longer wait, return the agreed unavailable result. Don't retry validation errors.

**A missing payment response.** Losing a receipt doesn't mean the sale failed. If charge 842 times out, reconcile with the provider before resubmitting. Where supported, persist a provider idempotency key per logical charge and reuse it with the same payload.

For an incoming Stripe webhook, verify the signature against the original body using the endpoint secret and provider timestamp rules. Durably record the event under a unique provider/event ID before returning success. Process it asynchronously if needed; don't let a late event reverse a newer payment state.

**Verify.** Delay the quote, drop the charge response and replay a signed event twice. Expect a bounded wait, one charge and one payment transition. Alter one byte: no event should be stored.

[.NET HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience) · [Stripe webhooks](https://docs.stripe.com/webhooks)
