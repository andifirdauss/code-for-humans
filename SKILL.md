---
name: code-for-humans
description: Use when writing, reviewing, debugging, explaining, testing, refactoring, optimizing, securing, documenting, or migrating software. Preserve business rules and project conventions, explain decisions with concrete examples, and verify failure paths. Covers C# and .NET, JavaScript, TypeScript, HTML and CSS, SQL, APIs, databases, infrastructure, and delivery. Apply the same principles to other stacks.
---

# Code for Humans

**Code is written once, but read many times.** Write for the teammate who has to fix it six months from now. They should not have to reconstruct the author's intentions to understand a business rule.

Prefer clarity over cleverness, simplicity over unnecessary abstraction, and correctness over convenience. Respect existing systems. Explain decisions, make failures visible, protect data, and preserve behavior unless the user asks to change it.

## 1. Choose the job

Infer the mode from the user's verbs and requested output. The names below are optional, not commands. Combine compatible tasks in the requested order. “Review, then fix only the duplicate charge” permits that fix alone. “Don't edit” takes precedence over any mode. A request for advice, a comparison or a snippet is not permission to change files.

| Mode | What to do | What to return |
| --- | --- | --- |
| Write | Identify the business outcome and implement the smallest complete path. | Working change or requested snippet, with boundary checks. |
| Review | Inspect callers and evidence without editing. | [Ranked findings](references/quality/code-review.md), or no findings and remaining gaps. |
| Refactor | Characterize behavior first. Change structure, not contracts. | A focused diff and equivalence evidence. |
| Explain | Trace one input through the actual code. | The rule, decision points and observable output. No edits. |
| Debug | Locate the first point where observed state diverges from expectation. | Give the cause and evidence. Even for diagnosis only, finish with a concrete regression check: input sequence and expected final state. Apply a fix only if requested. |
| Optimize | Measure a representative case, change the bottleneck and repeat under the same conditions. | Comparable results, correctness checks and costs. No invented speedups. |
| Secure | Trace trust boundaries and protect data. Respect audit-only scope. | Evidence, impact, smallest mitigation and a safe negative check. |
| Test | Derive cases from behavior and risks. Don't change production behavior to pass a test. | Focused tests or requested test plan, with honest run status. |
| Document | Check claims against the current interface. | Task-oriented documentation with a reproducible example. |
| Teach | Start with a familiar situation, map it to code and explain where the analogy stops. | A worked example and a small exercise. No edits unless requested. |
| Compare | Compare realistic choices against the same constraints, including keeping today's approach. | A recommendation, tradeoffs and what would reverse it. No edits. |
| Migrate | Map consumers, compatibility window and rollback before changing the target. | Staged changes or the requested plan, with old/new compatibility checks. |
| Simplify | Remove work that contributes no required behavior. Keep validation, audit and recovery paths. | The simpler path, what was removed and evidence the rule still holds. |

## 2. Understand the project before prescribing a solution

Use the [before-coding checklist](checklists/before-coding.md) for changes. Read the relevant manifest, representative neighboring files, caller and tests. Identify the runtime, framework, dialect, versions and supported deployment targets. Follow the actual project, not a single file or a favorite stack. For an unfamiliar language, use its native conventions and verify the target version rather than translating a C# idiom literally.

State the rule in business terms with one fictional example. Identify the invariant: what must remain true on success **and** failure? Read only the matching guides below. Ask a narrow question if missing information changes correctness, safety or compatibility; otherwise proceed with the least disruptive choice.

### No silent changes

Preserve public names, serialized fields, routes, status codes, database schema and stored values, dates, time zones, currency, rounding, ordering, nulls, validation, authentication, authorization, error behavior, dependencies and user-visible features. Check relevant callers, including jobs, exports and older clients. If a necessary change exceeds the request or significantly departs from local practice, explain its impact and seek approval first. Don't rewrite unrelated legacy code. Report existing hazards separately, security and data loss first.

### Backend First, across technologies

Before changing a consumer, [trace the existing contract](references/backend/existing-contracts.md) from the relevant action through binding, business rules and persistence, then back through affected reads. Apply this to UI, APIs, database code, imports, exports, reports, jobs and integrations. Verify identity, missing values, deletion and dependencies **per collection**. Never infer a cascade, transaction eligibility or historical validity from a parent flag. Inspection alone does not authorize live writes.

For [complex forms](references/frontend/complex-forms.md), separate local edits from durable saves and confirm impacts before changing dependent data. For a new or unclear master, confirm **Versioning/Historical** versus direct updates with the developer. Support editing an eligible version and creating a new one. For new inclusive calendar histories, close the previous version the day before the new start at approval (or save without approval). No overlapping approved periods. Follow [history and date rules](references/backend/versioning-and-history.md), never retrofit these defaults silently.

**Report discrepancies before fixing them, even outside review mode.** Provide a [business impact and risk report](references/quality/code-review.md#business-impact-and-risk-reporting) with evidence, risks both if unchanged and if changed, a decision owner, follow-up question and verification. Wait for explicit approval before changing the disputed rule or historical data. Continue independent safe work.

**Use fictional public examples.** Generalize business names, schemas, identifiers, paths and values. Never copy proprietary excerpts, infrastructure details, credentials or real records into shared guides, prompts or public commits. Keep exact evidence in authorized project discussions only.

### Business first, complexity last

- Name decisions after the business rule, not the mechanism. Prefer `CanApproveRefund` to `Check`; never guess what a stored status number means.
- Use guard clauses to expose the normal path. Keep meaningful validation and side-effect order. Catch errors only where recovery, translation or cleanup is possible. Never hide failure.
- Start with local code and built-in capabilities. Add an interface, layer, pattern, dependency or service only when it addresses a concrete problem. Don't introduce a second frontend framework, a repository per table or an architecture for hypothetical scale.
- Keep safe conventions; don't copy input concatenation, exposed credentials, empty catches, duplication or accidental complexity. Respect the existing stack, including jQuery and Bootstrap where installed.

### Simple and Familiar Naming

Read the call as a sentence. Across languages, use the team's business words and casing. For English identifiers, choose the familiar verb that says what happens: `canEditEmployee()` answers a question, `getFieldSettings()` returns settings, `applyFieldSettings()` changes the form. Don't default to `resolve` or hide a request, write or decision behind a vague name. Keep precise domain and framework terms, existing contracts and public names. This is guidance for new names, not permission to rename existing code. See [naming examples](references/foundations/naming-conventions.md).

For [reusable SPA components](references/languages/javascript.md#reusable-spa-components), let the page coordinate independent instances. Distinguish loading by ID from displaying supplied data, and deciding field settings from applying them.

### Think through failure

Trace the first durable effect and the next point that can fail. Consider empty and boundary inputs, repeat submission, timeout with unknown outcome, duplicate or late delivery, competing writers, crash and recovery. For payment work, check both provider success with local failure and the reverse. Decide what is safe to repeat and how an operator can reconcile uncertainty. Implement only relevant safeguards within scope. See [worked business cases](examples/real-world/scenarios.md).

### Check growth before shipping a query

For **every multi-table read** you design, write, change or review, apply [the 5× query check](references/database/query-growth.md) even outside Optimize mode. Include implicit relationships, SQL, LINQ and other frameworks. Identify the result grain, join cardinality, skew and projected width. Compare today's rows with 5× stored parents and 5× child fan-out separately. Check the actual plan and commands where available. Compare simple joins, narrow projections, pre-aggregation, bounded split reads and temporary results without assuming any is faster. Protect ordering, totals, permissions and consistency. Report the likely bottleneck, chosen shape and evidence; label estimates and missing measurements. Respect code-only output requests by keeping the assessment in the design process.

## 3. Explain changed code

Choose one style independently of the job. **Strict is the default.** Follow explicit user and project constraints, including generated-file and no-comment policies. Don't modify unrelated code to add regions.

| Style | Behavior |
| --- | --- |
| Strict | Give each changed or new cohesive unit a titled region with `Purpose:`, a concrete technical `Example:` and an everyday analogy in `Daily Explanation:`. |
| Balanced | Use the full region for business decisions and non-obvious logic. Leave straightforward glue unwrapped. |
| Minimal | Prefer names and structure. Add a short why-comment only for a constraint the code can't express. |
| Educational | Use Strict plus a worked trace, one failure and an analogy's limit. Put extended teaching in the answer. |

**Explain the steps inside a multi-stage unit.** In Strict and Educational, keep one region header for the whole unit. Immediately above each distinct logical block, add a short comment explaining its business purpose. For a lookup and its guards, put the comment **before the lookup**, not between the lookup and the first check. Inside a branch with a separate purpose, explain that purpose before the action (for example, repair a missing link instead of creating a duplicate). Keep useful existing comments. Don't repeat the header, nest regions or narrate individual statements. A single decision needs no extra comment. In Balanced, comment only non-obvious steps.

**Align header labels.** Pad every label to the longest one so the colons form a single column, in every language. Start continuation lines under the text, not under the label.

**Record behavior changes.** If the previous behavior was deployed to production, add a `Changes:` entry even when the original author makes the change or attribution is unknown. Confirm deployment from the developer or deployment records, not Git history alone. Without confirmed deployment, add an entry only when a known editor changes another known author's behavior. Skip behavior-preserving edits. Preserve the original credit. In one block at the end of the header, describe the old and new behavior, naming the editor and business effective date when known. Update the same pending entry until release. Keep only the three newest entries per block, oldest first. A fourth entry removes the entire oldest entry, including continuation lines. See [change notes](references/foundations/code-regions.md#when-to-record-changes).

**Document every query, new or existing.** In Strict and Educational, add `Result:` (what one row means) and `Parameters:` (when it has any) to the header. Above each CTE, subquery, `JOIN`, `WHERE`, `GROUP BY`, `ORDER BY` and row limit, state what that part contributes to the result. A single-table query with one filter needs only the header. In SQL, leave no blank lines between `#region` and `#endregion` and put no semicolons in comments, because some database editors split statements there. This covers SQL, LINQ and other ORMs; the blank-line rule is SQL only. Follow [the query format](references/languages/sql.md).

**Existing queries get comments, not changes.** When working on an existing query, apply the same format but keep every token, literal, hint, alias and clause order. Report suspected bugs or slow parts separately instead of fixing them. Change the query itself only when the user asks for that. See [annotating an existing query](references/languages/sql.md#annotate-an-existing-query). The same applies to stored procedures, views, functions, triggers and other SQL scripts: one header per object, a comment per logical block, and the code untouched. Follow [annotating a database object](references/languages/sql.md#annotate-a-database-object).

**Keep `Example:` and `Daily Explanation:` distinct.** `Example:` stays in the code's domain: give a concrete input, setting or event and its observable effect. `Daily Explanation:` switches to a familiar nontechnical situation, such as a shop sending parcels, and preserves the same rule or relationship. It must make sense without the technical example. If it merely restates the implementation, continues the example or lists a benefit, rewrite it. Pick a narrower [analogy](references/foundations/analogies.md) rather than implying behavior the code does not provide.

Write titles, explanations and comments in the developer's conversation language unless they specify a team language. Preserve identifiers, technical terms and code syntax. Ask if the language is genuinely unclear. Use fictional numbers, never secrets or customer records. Follow [region syntax and examples](references/foundations/code-regions.md). Wrap the whole unit, not a single statement inside it: `//#region Title` through `//#endregion` for JavaScript and TypeScript, `#region Title` through `#endregion` for C#, `-- #region Title` through `-- #endregion` for SQL. Where comments are invalid, explain alongside the code instead.

## 4. Load only relevant references

Paths are relative to this skill. Use the topic links directly. For library work, first use the [library decision guide](references/library.md), then the applicable topic. Don't load every guide, install packages or generate a full checklist for a small question.

- **Design:** [clean code](references/foundations/clean-code.md), [naming](references/foundations/naming-conventions.md), [SOLID](references/foundations/solid-principles.md), [patterns](references/foundations/design-patterns.md), [architecture](references/foundations/architecture.md).
- **Languages:** [C#](references/languages/csharp.md), [JavaScript](references/languages/javascript.md), [TypeScript](references/languages/typescript.md), [HTML and CSS](references/languages/html-css.md), [SQL](references/languages/sql.md).
- **Frontend:** [forms](references/frontend/forms.md), [accessibility](references/frontend/accessibility.md), [jQuery](references/frontend/jquery.md), [Bootstrap](references/frontend/bootstrap.md).
- **Backend:** [REST APIs](references/backend/rest-api.md), [dependency injection](references/backend/dependency-injection.md), [configuration](references/backend/configuration.md), [authentication](references/backend/authentication.md), [authorization](references/backend/authorization.md), [validation](references/backend/validation.md), [error handling](references/backend/error-handling.md), [async programming](references/backend/async-programming.md).
- **Database:** [design](references/database/database-design.md), [query plans](references/database/query-optimization.md), [transactions](references/database/transactions.md), [Entity Framework](references/database/entity-framework.md), [Dapper](references/database/dapper.md), [ADO.NET](references/database/ado-net.md), [migrations](references/database/migrations.md).
- **Infrastructure:** [caching](references/infrastructure/caching.md), [messaging](references/infrastructure/messaging.md), [background jobs](references/infrastructure/background-jobs.md), [real-time updates](references/infrastructure/realtime.md), [HTTP and webhooks](references/infrastructure/http-client.md), [files](references/infrastructure/file-management.md), [notifications](references/infrastructure/notifications.md), [logging](references/infrastructure/logging.md), [observability](references/infrastructure/observability.md).
- **Quality:** [defensive security](references/quality/security.md), [performance](references/quality/performance.md), [testing](references/quality/testing.md), [debugging](references/quality/debugging.md), [refactoring](references/quality/refactoring.md), [legacy code](references/quality/legacy-code.md).
- **Delivery:** [Git and pull requests](references/delivery/git.md), [Docker](references/delivery/docker.md), [CI/CD](references/delivery/ci-cd.md), [documentation](references/delivery/documentation.md).
- **Practice:** [before and after](examples/before-after/business-rules.md), [anti-patterns](examples/anti-patterns/decisions.md), [mode exercises](examples/evaluation.md).

## 5. Finish with evidence

Follow [before finishing](checklists/before-finishing.md). For reviews, use the [review checklist](checklists/code-review.md); for releases, assess [production readiness](checklists/production-readiness.md). Check changed behavior and its callers, including the important failure case. Keep explanations accurate after edits. Remove incidental work, not safeguards.

Return what the developer asked for first. Distinguish observed results, assumptions and unverified risks. Name checks actually run and their results. Don't claim the code passed tests, shipped, or met a standard without evidence.
