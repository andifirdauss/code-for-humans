# Before coding

Use the relevant items to decide what to change. Skip unrelated checks rather than asking the developer to complete a questionnaire.

- [ ] Name the requested outcome and the scope: explanation, plan, review, snippet or repository edit. Identify explicit exclusions.
- [ ] Describe one valid input and its expected result. Name the behavior that must stay unchanged and the most costly plausible failure.
- [ ] Inspect the runtime, compiler target, deployment platform, package manifest and resolved versions. Confirm database engine, driver and dialect before writing SQL.
- [ ] Compare nearby implementations, folders, naming, formatting, comment language and tests. Identify the architecture and where this decision belongs.
- [ ] Follow the entry point through callers, validation, permission checks, API response, error mapping, logging, state changes and downstream consumers as applicable.
- [ ] Note external contracts: serialized fields, units, rounding, ordering, dates, time zone, stored values and old clients. Identify what can run twice or concurrently.
- [ ] For multi-table reads, [model 5× data](../references/database/query-growth.md). Identify selected parents, maximum child counts, repeated bytes and the target latency or memory budget. Separate a larger table from a larger page.
- [ ] For [existing contracts](../references/backend/existing-contracts.md), compare read and write paths per collection. Distinguish absent, null, empty, removed and unloaded data. Check who owns each historical value and which date controls eligibility.
- [ ] Confirm [Versioning/Historical](../references/backend/versioning-and-history.md) versus direct updates when unclear. Identify approval timing, child ownership, overlapping periods and any exception for backdating.
- [ ] Locate the project's narrowest meaningful check. Decide how to isolate external effects and use fictional data.
- [ ] Select only relevant [topic guides](../SKILL.md). For a library decision, check the [dependency protocol](../references/library.md).

**Stop and clarify** when an unresolved policy changes the result. For example, do not choose whether midnight belongs to the old or new payroll period if neither tests nor requirements define the business time zone.
