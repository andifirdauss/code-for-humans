# Backend First: follow a value out and back

Before changing a consumer of an existing backend, explain one real operation using fictional values. Trace only the paths that could change its outcome. The rule applies to forms, APIs, SQL, ORMs, reports, jobs, spreadsheets and integrations, regardless of language.

## Find the actual contract

1. Start at the action: opening a document, saving a draft, approving, correcting, duplicating, cancelling and deleting may reach different code. Find the caller, endpoint or message, binding and defaults, then the business decision and actual write. Follow mappings, loops, procedures, constraints, triggers and scheduled work where relevant. A DTO shows shape, not behavior.
2. Trace reads back through detail, lookup, validation, downstream transactions, exports or reports that use the changed values. Compare identity, status filters, date basis, precision, time zone, ordering and fallback. A successful save does not prove tomorrow's lookup works.
3. For each affected collection, record who owns it, whether the read is complete, which IDs link it, what creates or updates it, how removal is expressed, what the server returns and which consumers rely on it. Check authorization, concurrency, transaction boundaries, attachment handling and what remains after partial failure. Derive only the facts needed for this task.
4. Cite the decisive code or authorized metadata in the private analysis delivered to the team. If the backend is unavailable, use contracts, fixtures and documented payloads as limited evidence. Name what they cannot establish. Do not issue writes, deploy SQL or call a live business action to find out. Ask a narrow question before risking data loss. Continue independent safe work.

For a new backend serving old clients, inspect those consumers first. For a new system agree the contract together. Don't migrate an existing identity scheme, date policy or persistence strategy as a side effect of frontend work.

## A collection is a contract, not just an array

| Evidence in the write path | Consequence for the caller |
| --- | --- |
| Server loops over supplied IDs and flags removed rows | Keep persisted removals in the payload with the documented marker. |
| Server compares all stored IDs with the submitted set | A missing row can mean deletion. Send the complete required set, never just a filtered page. |
| Server replaces a collection | Check dependent references, ID stability and audit history before relying on old child IDs. |
| Server closes a period or deactivates a parent | Do not infer child deletion. Check independent lifecycles and the actual read predicates. |
| History is append-only, or attachments use a separate endpoint | Don't overwrite history or repeat an upload as part of a general retry. |

Check **omitted**, **null**, **empty list**, **explicit removal** and **not yet loaded** separately. A binder may collapse states. An unopened tab is not proof that no records exist. If a complete list is required, obtain it or block that save rather than substituting an empty array. The server remains authoritative for permissions, totals, workflow transitions and relationship validity. A preview must use the confirmed rule and units.

**Example:** a travel request has two saved stops and one receipt. Saving a note must preserve both stops even when the stops tab was never opened. Removing the receipt uses its own action, not an empty list of stops. Test both operations against the documented contract, then read the saved request back in an isolated environment. A timeout after commit is an unknown outcome, not permission to repeat the write.

For a complex entry point, add only verified metadata to its existing header: source and save action, identity and deletion per collection, dependencies in both directions, date basis and workflow. Explain local versus durable effects at the relevant blocks. Never invent missing policies or publish internal identifiers in examples.

See [nested forms](../frontend/complex-forms.md), [Versioning/Historical](versioning-and-history.md) and [reporting conflicting rules](../quality/code-review.md#business-impact-and-risk-reporting).
