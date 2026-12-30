# Decide whether a library belongs here

Start with the problem, not a package name. Read this guide and **one matching topic**. The topic supplies the worked decision. Use the project's actual version and deployment context for installation, license and API details. A named product is an option to evaluate, not permission to install it.

## Select the question

| Need | Read | Decision to make first |
| --- | --- | --- |
| Message brokers | [Messaging](infrastructure/messaging.md) | Must a committed change reach another process even after a crash? |
| SignalR or other live updates | [Real-time delivery](infrastructure/realtime.md) | Who may see the event, and how will a disconnected client recover? |
| Background jobs | [Background jobs](infrastructure/background-jobs.md) | Can a run be skipped, interrupted or repeated? |
| Logging | [Logging](infrastructure/logging.md), [observability](infrastructure/observability.md) | What question must an operator answer without seeing private data? |
| Dapper and other data access | [Dapper](database/dapper.md), [Entity Framework](database/entity-framework.md), [ADO.NET](database/ado-net.md) | Who owns the query, mapping, connection and transaction? |
| Cache or integration | [Caching](infrastructure/caching.md), [HTTP](infrastructure/http-client.md), [notifications](infrastructure/notifications.md), [files](infrastructure/file-management.md) | What is the source of truth if a copy becomes stale or delivery is uncertain? |
| Application setup | [Dependency injection](backend/dependency-injection.md), [configuration](backend/configuration.md), [authentication](backend/authentication.md) | Which part creates the object, sets its lifetime and supplies secrets? |
| Existing UI stack | [jQuery](frontend/jquery.md), [Bootstrap](frontend/bootstrap.md) | Is this possible with the components and native features already available? |

## Build a decision record, not a sales pitch

Use the following questions for **each** library, including ones not listed. Keep routine answers short. For a full decision guide, cover every applicable row and say why a step such as installation isn't needed. If evidence is missing, label it unverified rather than supplying a plausible command or license.

| Section | What to establish |
| --- | --- |
| What is it? | Describe one responsibility, the owner of state and what the library cannot guarantee. |
| Daily analogy | Map that responsibility to a familiar task and explain one limit of the comparison. |
| When to use | Identify a requirement the existing approach cannot satisfy. |
| When not to use | Name a simpler case where the extra component adds more failure paths than value. |
| Prerequisites | Read the manifest and resolved dependencies. Confirm runtime, service, provider, platform and version compatibility. |
| License | Check the exact distribution's license and notices, including optional modules, hosting terms and redistribution where relevant. Cite the source. Escalate uncertainty rather than promising compliance. |
| Installation | Reuse the installed version. For an approved addition, verify the official version-specific instructions, project package manager, pinning policy and lockfile changes. Include a way to undo it. |
| Configuration | Identify required settings, validation, ownership, resource lifetime and how secrets are supplied. Never print credentials. |
| Implementation | Trace a call from the composition root to an observable result. Use direct APIs and group related registrations so startup stays readable. |
| Real-world example | Give a fictional ID, input and expected business effect. |
| Error handling | Distinguish failure before dispatch, unknown outcome and confirmed rejection. Identify who retries, reconciles or stops. |
| Security | Limit permissions, destinations and stored fields. Show how the intended recipient is selected. |
| Performance | Name the resource at risk and one measurable limit: latency, open connections, queue age, payload size or memory. |
| Common mistakes | Describe a specific mistake, its symptom and the smallest correction. |
| Testing | Check the real boundary in an isolated environment. Include one success, one failure and recovery or repetition. |
| Alternatives | Compare keeping the current stack with the smallest viable change. State what evidence would reverse the decision. |
| Official references | Link the relevant official release documentation, API and license for the resolved version. Don't treat an overview or a tutorial for a different version as confirmation. |

## Worked decision: one receipt per settlement

An existing service records settlement S17. The receipt may arrive late, but must not disappear after a restart. A broker is like a post office: it can accept mail, not prove that the intended reader received it. If the existing database-backed worker can reliably collect pending receipts, a second messaging service adds deployment and support costs without addressing the save/publish gap.

Keep the current worker **if** it can record the pending receipt in the settlement transaction. Key the intent by settlement and receipt type. If two workers compete, only one may claim a given attempt. If the sender times out after accepting it, reconcile the provider's reference before resending. A unique local row alone cannot guarantee a single external email.

No new installation is needed for that choice. Keep only an authorized recipient reference in the work item, load credentials from configuration and monitor the oldest pending item. Check a restart after commit, two deliveries of S17 and a timeout after acceptance. Expect one settlement and a recoverable receipt state. Reconsider a broker if independent consumers need separate delivery and recovery policies.
