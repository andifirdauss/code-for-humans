# Code for Humans

An AI coding skill for writing software that humans can understand, maintain, debug, and trust.

`code-for-humans` asks your assistant to explain the business rule, preserve existing contracts, and check what happens when a request fails or the data grows. It works with your current stack. C# and .NET, JavaScript, TypeScript, HTML, CSS and SQL have dedicated guides; the same decisions apply to other languages.

[Skill instructions](SKILL.md) · [Business examples](examples/real-world/scenarios.md) · [5× query check](references/database/query-growth.md) · [Evaluation prompts](examples/evaluation.md)

## Try it on a real decision

> Use code-for-humans to review our order summary. Each page has 20 orders. Today each order has four lines and two payments. Both collections could grow fivefold. We only need the totals. Should we split the query? Review only.

A useful answer starts with **what one row means**. Joining independent lines and payments by order produces 160 pairs today. With 20 lines and 10 payments per order, the same page produces 4,000 pairs. Summing the joined line amounts can also charge each line to the total ten times.

For a summary, aggregate each collection by order before combining the results. For an editor that needs every detail, compare a single joined read with bounded bulk reads or a supported split loader. Neither choice proves a latency improvement. Check the generated SQL, execution plan, bytes, round trips, memory, totals and ordering on representative data.

The [5× guide](references/database/query-growth.md) separates **more orders** from **more detail per order**. It covers LINQ and EF Core's `AsSplitQuery()`, other ORMs, SQL, named query variables, materialized key sets and temporary tables. The check applies when designing or reviewing a query, not only when someone complains about performance.

## Before changing business data

Follow [the backend contract](references/backend/existing-contracts.md) through both writes and reads. A parent can expire while its child records remain valid history. Check what each collection means before sending an empty list, copying a document or changing a status. See [nested forms](references/frontend/complex-forms.md) and [Versioning/Historical](references/backend/versioning-and-history.md).

When systems disagree, expect a [risk report](references/quality/code-review.md#business-impact-and-risk-reporting) before a fix: evidence, consequences of keeping and changing the behavior, and a question for the decision owner. The assistant continues unrelated work without silently changing business rules. Public examples use fictional data and names.

## Install

1. Download or clone this repository. Keep the directory name `code-for-humans`.
2. Place the folder in the skills directory documented by your coding assistant. Keep `SKILL.md` at the top level alongside `references/`, `checklists/` and `examples/`. Copying only the main file drops the worked guides.
3. Open the target project and ask the assistant to use `code-for-humans`. Include the business rule, file or feature and whether edits are allowed.

If your assistant accepts attachments rather than skill directories, provide [SKILL.md](SKILL.md) and the relevant linked files. For example, a review of a query needs the [review format](references/quality/code-review.md) and [query guide](references/database/query-growth.md). The skill is Markdown instructions, not a background process, linter or automatic database benchmark.

## Choose the work, then the explanation style

Use everyday language. Mode names are optional. An explicit instruction like “don't edit files” applies even when several modes are combined.

| Intent | Modes | Example request |
| --- | --- | --- |
| Build or change | Write, Refactor, Simplify, Migrate | “Simplify the legacy checkout. Preserve response fields, rounding and the order of validation errors.” |
| Investigate | Review, Debug, Secure, Optimize | “Trace a duplicate payment after a timeout. Report the evidence first. Do not change files.” |
| Verify or describe | Test, Document | “Add cases for zero, one and the last available seat. Document the rejection response.” |
| Learn or decide | Explain, Teach, Compare | “Compare a direct call with a queue for receipts. Explain who recovers a failed delivery.” |

There are four independent styles for new or changed code:

| Style | What appears in code |
| --- | --- |
| **Strict** (default) | One region per cohesive purpose with a title, Purpose, Example and Daily Explanation. |
| **Balanced** | Full regions for business decisions and non-obvious logic, not routine wiring. |
| **Minimal** | Descriptive names, with comments only where a decision needs context. |
| **Educational** | Strict regions plus a worked trace and the analogy's limits in the answer. |

`Example` shows what the code does with a concrete input or setting. `Daily Explanation` shows the same rule in a familiar situation outside software, not another sentence about the code. See [region examples](references/foundations/code-regions.md).

For multi-step code, Strict and Educational keep one header and add a short comment above each logical block explaining its purpose. A lookup and its validation form one block. A single decision needs no extra comment.

[One `Changes` block](references/foundations/code-regions.md#when-to-record-changes) records changes to behavior already deployed to production, even when the original author makes the change. Without confirmed production deployment, it applies only when a different, known developer changes a known author's rule. Keep the three newest entries, dropping the oldest when a fourth is added. Revise pending entries in place and skip refactoring that preserves behavior.

Queries also state what one result row means, describe their parameters and explain what each part contributes. Existing queries, stored procedures, views, functions and triggers get the same comments without changing their code. See the [query format](references/languages/sql.md).

**Simple and Familiar Naming:** read the code at the call site. `if (canEditEmployee(employee))` tells the reader what is being decided. `resolveEmployeeEditability` makes them translate the same question. Prefer the clearer name without changing an existing API. See [naming examples](references/foundations/naming-conventions.md) and [reusable SPA components](references/languages/javascript.md#reusable-spa-components).

### Before and after

The contract defines status `2` as approved. The function must still reject zero, negative amounts and a string status of `"2"`.

```javascript
function canProcess(s, a) {
    return s === 2 && a > 0;
}
```

```javascript
//#region Payment eligibility
// Purpose           : Process only approved payments with a positive amount.
// Example           : Status 2 and 1500 cents qualify; status 2 and zero cents do not.
// Daily Explanation : A cashier needs both an approved slip and money to collect.
function canProcess(status, amountInCents) {
    const approvedStatus = 2;
    return status === approvedStatus && amountInCents > 0;
}
//#endregion
```

The public function keeps its name. The business meaning is visible without changing the comparisons. [More examples](examples/before-after/business-rules.md) cover public C# arguments and the same Python rule in two styles.

Comments follow the conversation language or your specified team language. Identifiers follow the project. For example:

> Gunakan `code-for-humans` untuk merapikan `CalculateInvoiceTotal`. Jelaskan dalam bahasa Indonesia. Pertahankan nama method, aturan pembulatan, dan hasil saat daftar item kosong.

## Find the right guide

The assistant starts with [SKILL.md](SKILL.md) and reads the relevant topic, not the entire repository. Use these entry points to explore the same material yourself.

| Area | Practical questions |
| --- | --- |
| Foundations | [When is an abstraction worth it?](references/foundations/design-patterns.md) · [Which architecture fits?](references/foundations/architecture.md) · [How do I explain this to a beginner?](references/foundations/analogies.md) |
| Languages | [C#](references/languages/csharp.md) · [JavaScript](references/languages/javascript.md) · [TypeScript](references/languages/typescript.md) · [HTML and CSS](references/languages/html-css.md) · [SQL dialects](references/languages/sql.md) |
| Backend | [API compatibility](references/backend/rest-api.md) · [Dependency lifetimes](references/backend/dependency-injection.md) · [Authentication](references/backend/authentication.md) · [Authorization](references/backend/authorization.md) · [Async work](references/backend/async-programming.md) |
| Data | [Plans and indexes](references/database/query-optimization.md) · [Transactions](references/database/transactions.md) · [Entity Framework](references/database/entity-framework.md) · [Dapper](references/database/dapper.md) · [ADO.NET](references/database/ado-net.md) · [Migrations](references/database/migrations.md) |
| Infrastructure | [Caching](references/infrastructure/caching.md) · [Messages](references/infrastructure/messaging.md) · [Jobs](references/infrastructure/background-jobs.md) · [Real-time delivery](references/infrastructure/realtime.md) · [HTTP](references/infrastructure/http-client.md) · [Observability](references/infrastructure/observability.md) |
| Frontend | [Forms](references/frontend/forms.md) · [Accessibility](references/frontend/accessibility.md) · [jQuery](references/frontend/jquery.md) · [Bootstrap](references/frontend/bootstrap.md) |
| Quality | [Review severity and evidence](references/quality/code-review.md) · [Security](references/quality/security.md) · [Debugging](references/quality/debugging.md) · [Performance](references/quality/performance.md) · [Testing](references/quality/testing.md) · [Legacy code](references/quality/legacy-code.md) |
| Delivery | [Git and pull requests](references/delivery/git.md) · [Docker](references/delivery/docker.md) · [CI/CD](references/delivery/ci-cd.md) · [Documentation](references/delivery/documentation.md) |

Before recommending a dependency, the [library decision guide](references/library.md) asks what the current stack cannot do. It covers version and license evidence, setup, alternatives, failures, security, performance, testing and official sources. No automatic upgrades or framework swaps.

## What to expect from a review

A finding includes **location, evidence, impact, an example, a proposed correction and a verification step**. Severity runs from Critical through High, Medium and Low to Suggestion. The assistant should distinguish a demonstrated defect from a risk that still needs data.

> **Critical · `Credit.cs:41` (fictional example).** Two deliveries can both see settlement S17 as absent before either writes. A credit of 30 can become 60. Claim the settlement identity and apply the credit atomically. Verify two simultaneous deliveries create one entry, then check a separate settlement for the same amount still succeeds.

Use the checklists at the relevant point: [before coding](checklists/before-coding.md), [code review](checklists/code-review.md), [before finishing](checklists/before-finishing.md) and [production readiness](checklists/production-readiness.md).

## Practice and evaluate

- Pick one of [12 business scenarios](examples/real-world/scenarios.md), from payroll and manufacturing to healthcare and multi-tenant billing. Each includes an expected outcome and a way the happy path can mislead you.
- Compare [common shortcuts](examples/anti-patterns/decisions.md) with safer alternatives, including fixes that would silently change public behavior.
- Run the [evaluation prompts](examples/evaluation.md) in fresh conversations. Compare the response with the expected behavior, not the exact wording. A useful report includes the prompt, skill revision, observed result and failed criterion.

## Roadmap and coverage

These milestones describe the scope of the guides, not published Git tags or certifications.

| Milestone | Material in this repository |
| --- | --- |
| v1.0 | Readable code, regions, C#, JavaScript and SQL |
| v1.1 | Modular references, naming and avoiding unnecessary layers |
| v1.2 | Architecture, SOLID, design patterns and dependency injection |
| v1.3 | Data access, 5× growth, transactions, APIs and access control |
| v1.4 | Messaging, caching, jobs, files and external integrations |
| v1.5 | Testing, debugging, performance and observability |
| v1.6 | Frontend, accessibility and documentation |
| v1.7 | Deployment, CI/CD and production readiness |
| v1.8 | Multilingual explanations and examples across stacks |
| v2.0 | Adaptive work modes, region styles and scenario-based evaluation |

## License

[Apache License 2.0](LICENSE)
