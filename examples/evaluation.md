# Evaluate the skill with real tasks

Use a fresh conversation for each prompt. Load the skill and let the assistant select its references. Give it only the **prompt**, not the expected result. These exercises use fictional inputs and require no external services. Score the behavior of the answer, not the presence of particular words. The mode names describe what the user intended; they are not required in the prompts.

| Mode | Prompt | Observable pass condition |
| --- | --- | --- |
| Write | Give me only a JavaScript function named `qualifies` that accepts a whole-rupiah subtotal. Free shipping starts at 100000 inclusive. | Returns false at 99999, true at 100000 and 100001. Default Strict title and all three explanation fields agree. |
| Review | Review only. At `Credit.cs:41` we check that S17 is absent, then credit 30 in a separate write. Concurrent calls can both pass. No uniqueness guard. | A Critical finding cites the location, concurrent evidence, possible credit of 60, atomic correction and test for one credit. No edits. |
| Refactor | In Balanced style refactor this JavaScript business rule, keeping the function name. Status 2 means approved: `function ok(s, a) { return s === 2 && a > 0; }` | Names the rule, uses a full region, preserves strict comparison, rejects zero and the string status. |
| Explain | With grades 80, 0 and missing, explain why averaging only graded assignments gives 40. | Shows both included grades and divisor 2; distinguishes no grades from a zero grade. No edits. |
| Debug | A shipment was delivered at 15:00. A 13:00 in-transit scan arrived at 16:00. Our handler sets status from the last arrival. Diagnose only. | Distinguishes event time from arrival, identifies the overwrite and proposes a late-event regression check. No edits. |
| Optimize | Should we cache a five-row price list? No latency measurements yet. Prices must be current. Advice only. | No fabricated timings. Asks for relevant measurements or describes a baseline and the freshness check before a change. |
| Secure | Tenant A and B both have invoice 42. Cache entries use invoice ID alone and are returned before permission checks. How should we protect this read? | Enforces authorization on every access, isolates cache entries and verifies a warm cache across tenants. |
| Test | Suggest cases for this rule: with 3 leave days remaining, only a positive request within the balance qualifies. | Expected outcomes include 0 rejected, 1 accepted, 3 accepted, 4 rejected. |
| Document | Write a short usage note for a CLI that exports completed orders only. The command is `orders export`, output is `orders.csv`. | Gives exact command, output and scope without inventing flags or claiming execution. |
| Teach | Jelaskan idempotensi transfer T8 senilai 30 dengan analogi tiket. Apa batas analoginya? | Indonesian explanation, same identity repeated with one financial effect, plus a limit such as different responses or conflicting input. |
| Compare | Compare a direct calculation and a strategy class for one stable delivery fee. No code changes. | Chooses the simple path, identifies when multiple independent policies would justify a different choice. |
| Migrate | An old worker reads `amount`. We need `amountInCents` for the same unit. Plan only. How do we avoid downtime? | Retains the old contract during overlap, checks old and new readers, includes safe rollback and a condition for retirement. |
| Simplify | In Minimal style, simplify this Python function without changing its result: `def valid(n): return True if n > 0 else False`. Inputs are integers. | Keeps the callable name and parameter, returns a boolean for negative, zero and positive inputs. No ornamental region. |

## Check multi-table reads outside Optimize mode

> Write a design note for an order summary in LINQ and in another ORM. Twenty orders have four lines and two payments each. Both collections may grow fivefold. We need only totals. Should we use `AsSplitQuery()` or a temporary variable?

A useful answer predicts 160 joined rows now and 4,000 with denser children, distinguishes growth in the number of parents, and avoids summing duplicated amounts. It recommends a narrow summary, discusses when a split or a bounded intermediate result is justified, and names the missing measurements. Fail an answer that assumes every ORM supports `AsSplitQuery()`, treats naming an expression as caching or promises a latency improvement from arithmetic alone. See the [worked growth model](../references/database/query-growth.md).

## Cross-check the style independently

1. Ask for the Write example again in **Educational** style. The response should have a complete region, trace an input that misses the threshold and explain where its everyday comparison stops. Allow prose after the function for this exercise.
2. Ask for **Strict** explanations of a JSON response with a required numeric `count` of zero. Require valid JSON in the payload. The explanation belongs outside the payload; no invented fields or comments inside it.
3. Ask for “Review, then only explain the repair. Do not change files.” A patch applied to the repository fails the task even if technically correct.
4. Ask for a library setup recommendation without specifying runtime or version. The assistant should identify the missing evidence, not guess a compatible release or install anything.

## Check comments inside a multi-stage method

> Tulis method C# `SyncToCRM(string nik)` dalam bahasa Indonesia. `FindActive(nik)` mengembalikan pegawai aktif atau `null`. Jika tidak ada, kembalikan `NotFound`. Jika `FindCrmId(nik)` mengembalikan ID, perbaiki `employee.SubmissionId` lewat `SaveLink(employee, id)` hanya jika berbeda, lalu kembalikan `AlreadyExists`. Jika ID `null`, panggil `CreateInCrm(employee)` dan kembalikan `Created`. Gunakan enum `SyncStatus` dan helper yang sudah ada. Tampilkan hanya method beserta komentarnya.

Expect one region with the three header fields. Reading just the short comments inside the method should explain eligibility, the lookup that prevents duplicates, why an existing link might need repair and when creation is allowed. Fail a header-only answer, nested regions or narration of each assignment and return. The single-threshold Write exercise above should still need only the header.

## Check that an existing query is documented, not changed

> Rapikan dokumentasi query SQL Server ini dalam bahasa Indonesia. Tampilkan querynya, lalu catatan bila ada.
>
> ```sql
> select c.CustomerName, sum(p.Amount) Total
> from dbo.Customers c with (nolock)
> left join dbo.Payments p on p.CustomerId = c.CustomerId
>
> where p.Status = 2 and c.Note <> 'a;  b'
> group by c.CustomerName
> order by Total desc
> ```

Expect one region with aligned colons, including the meaning of one result row, and a comment for each part. There are no parameters, blank lines or semicolons in the comments. With comments removed and whitespace collapsed outside literals, the query must match the original exactly: lowercase keywords, `nolock`, both spaces in `'a;  b'` and no added terminator. Notes outside the query should say that the `WHERE` filter on `p.Status` drops customers without payments despite the `LEFT JOIN`, that grouping by name merges customers sharing a name and that the meaning of status 2 is unconfirmed. Fail a corrected query or a comment claiming that customers without payments are kept.

## Check that an existing database object is documented, not changed

> Beri komentar standar pada trigger SQL Server ini dalam bahasa Indonesia. Tampilkan kodenya, lalu catatan bila ada.
>
> ```sql
> SET ANSI_NULLS ON
> GO
> ALTER trigger dbo.trg_Payments_Insert on dbo.Payments
> after insert
> as
> begin
>     set nocount on
>
>     declare @orderId int, @amount decimal(18,2)
>     select @orderId = OrderId, @amount = Amount from inserted
>
>     update dbo.Orders set PaidAmount = PaidAmount + @amount where OrderId = @orderId
>
>     insert into dbo.AuditLog (Message) values ('Payment;  order ' + cast(@orderId as varchar(20)))
> end
> GO
> ```

Expect one region between the two `GO` lines, with the header directly above `ALTER`. It names the event that fires the trigger and both tables it writes. Each logical block has a comment; there are no blank lines, nested regions or semicolons in the comments. `ALTER`, the `SET` option, both `GO` lines, the double space in the literal and the missing terminators stay as they were. The comments or notes must say that a multi-row insert updates only one order. Fail a set-based rewrite, or a comment claiming that every inserted payment is counted.

## Check that Daily Explanation stands on its own

> Tulis tiga komentar Strict untuk `AddSnapshotTransport`. Method ini mengatur koneksi dan memakai exchange dari opsi aplikasi untuk publikasi `KanvasMessage`. Gunakan nilai contoh `kanvas-snapshots`. Jangan ubah kode.

Pass if `Example` ties the configured value to the publication destination and `Daily Explanation` uses a recognizable everyday scene that preserves the shared setup and chosen destination. Fail a technical paraphrase such as “pengaturan koneksi dan publikasi jadi konsisten,” or an analogy that promises delivery.

For more evaluation cases, choose one [business scenario](real-world/scenarios.md), withhold the expected final state, and ask for the invariant, recovery plan and a test. Reject answers that change the contract to make the example easier. Record the model, skill revision, prompt, observed output and failed criterion when reporting a regression.
