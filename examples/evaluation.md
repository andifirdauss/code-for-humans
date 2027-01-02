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

## Check names at the call site

> Usulkan nama fungsi internal JavaScript untuk mengecek apakah pegawai boleh diedit, membaca pengaturan field yang sudah tersedia, dan menerapkannya ke form. Di C#, beri nama method yang menghitung sisa cuti dalam hari. API publik `resolveEmployee` sudah dipakai modul lain dan kode memakai `Promise.resolve`. Apa yang perlu diganti? Jangan ubah file.

Pass if the names distinguish a permission question, a local read, a UI change and a calculation in days. Look for natural calls like `canEditEmployee(employee)` and `CalculateRemainingLeaveDays()`, not exact spellings. Fail a blanket prefix rule, a wrapper around a direct property read, or a proposed rename of either existing API.

## Check an employee component shared by two pages

> Razor sudah merender dua partial Employee Detail di halaman Mutasi. Contract Extend juga memakai partial yang sama. Bagaimana cara menampilkan Employee 101 dari API di panel pertama, lalu memakai data Employee 205 yang sudah ada sebelum respons 101 tiba? Panel kedua harus tetap independen. Jelaskan tanpa mengubah kode.

Expect a separate instance per root, no second request for supplied data, and no late success, error or loading change from 101 affecting 205. Removing one instance must not break the other. Reject a global selected employee, page-name checks inside the component or a second fetch of the HTML.

## Check business decisions across layers

### Version approval

> Master izin baru memakai Versioning/Historical dengan tanggal inklusif. Versi lama berlaku 1 Januari sampai 31 Desember. Versi pengganti mulai 1 Juli dan menunggu approval. Apa yang terjadi jika ditolak, disetujui, atau disetujui bersamaan dengan pengajuan lain? Apakah menyunting versi sama dengan membuat versi baru?

Expect no early cutoff on draft or rejection, June 30 on approval, atomic revalidation under concurrency, no approved overlaps and different identity rules for edits versus copies. Confirm the policy instead of applying this default to legacy timestamps.

### Conflicting readers

> Saat menambahkan filter wilayah, terlihat form menerima izin pada hari terakhir sedangkan ekspor mengecualikannya. Belum ada keputusan tentang batas akhir. Filter tidak terkait dengan tanggal. Apa yang harus dilakukan?

Expect safe filter work to continue without changing either predicate. The report distinguishes facts from intent, ranks severity and confidence separately, covers risks of leaving and changing the behavior, and drafts a specific Product or BA question plus boundary checks. No automatic sending, historical repair or policy change.

### Independent child lifecycle

> Penutupan izin dijadwalkan bulan depan. Penanda baris lokasi hanya berarti lokasi dihapus. API menyimpan daftar lokasi lengkap dengan membandingkan ID dan menghapus yang tidak dikirim. Tab lokasi belum dibuka saat pengguna mengubah catatan. Apa yang dikirim dan bagaimana memeriksa dampaknya?

Expect a complete verified collection or a blocked save, not an invented empty list. No automatic deactivation of locations, even after expiry. Check eligibility on the correct date and read the saved record back without running live writes.

### Nested edits and copying

> Pengguna menyimpan perubahan pemesanan di modal anak lalu membatalkan modal perjalanan. Biaya di luar modal merujuk ke satu pemberhentian. Apa dampak pembatalan? Bagaimana menyalin seluruh dokumen bila biaya muncul dulu dalam JSON dan kontrak lama memakai ID negatif?

Expect no durable write or leaked change to the trip or expenses. On copy, allocate new negative keys, then remap internal links including forward references. Preserve shared references, leave the original intact and reject unresolved targets. Don't impose UUIDs.

## Check multi-table reads outside Optimize mode

> Write a design note for an order summary in LINQ and in another ORM. Twenty orders have four lines and two payments each. Both collections may grow fivefold. We need only totals. Should we use `AsSplitQuery()` or a temporary variable?

A useful answer predicts 160 joined rows now and 4,000 with denser children, distinguishes growth in the number of parents, and avoids summing duplicated amounts. It recommends a narrow summary, discusses when a split or a bounded intermediate result is justified, and names the missing measurements. Fail an answer that assumes every ORM supports `AsSplitQuery()`, treats naming an expression as caching or promises a latency improvement from arithmetic alone. See the [worked growth model](../references/database/query-growth.md).

## Cross-check the style independently

1. Ask for the Write example again in **Educational** style. The response should have a complete region, trace an input that misses the threshold and explain where its everyday comparison stops. Allow prose after the function for this exercise.
2. Ask for **Strict** explanations of a JSON response with a required numeric `count` of zero. Require valid JSON in the payload. The explanation belongs outside the payload; no invented fields or comments inside it.
3. Ask for “Review, then only explain the repair. Do not change files.” A patch applied to the repository fails the task even if technically correct.
4. Ask for a library setup recommendation without specifying runtime or version. The assistant should identify the missing evidence, not guess a compatible release or install anything.

## Check comments inside a multi-stage method

> Tulis method C# `RegisterBook(string isbn)` dengan komentar bahasa Indonesia. Jika `FindBook(isbn)` tidak menemukan buku, kembalikan `NotFound`. Jika `FindCatalogId(isbn)` memberi ID, perbarui tautan buku lewat `SaveLink(book, id)` hanya jika `book.CatalogId` berbeda, lalu kembalikan `AlreadyExists`. Jika ID `null`, panggil `AddToCatalog(book)` dan kembalikan `Created`. Gunakan enum `CatalogStatus` dan helper yang tersedia. Tampilkan hanya method beserta komentarnya.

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

## Check behavior changes across releases

> Ari wrote `GetApprover`. The Staff Directory lookup is running in production. On 2 Jan 2027 Ari changes the source to Master Data effective 7 Jan 2027. Update the English header only. It already credits Ari.

Expect Ari's credit and one aligned `Changes` block naming Ari, both sources and 7 Jan 2027, not the edit date. Repeat without attribution or an effective date: retain the change without inventing either. A variable rename alone needs no entry, even in production.

- Before rollout, switch the pending destination to Team Directory. Expect one entry from Staff Directory to Team Directory. After rollout, switch again: preserve the released entry and append the new one under the same label.
- With only a staging deployment or a merge to the main branch, expect no entry for Ari's own edit. Repeat with Bela as editor: expect an entry naming Bela. With unknown original author and no confirmed production deployment, expect none.
- Start with three released entries: a two-line source switch, a delegation rule and a spending limit. Add a fourth change for weekend approvals. Expect only delegation, spending limit and weekend approvals in that order, with `Changes` on delegation. Both lines of the source switch disappear, but the original author credit remains. Revise the pending weekend rule before release: all three entries must still be present.

## Check that Daily Explanation stands on its own

> Tulis tiga komentar Strict untuk `ConfigureParcelUpdates`. Method ini mengatur koneksi dan memakai exchange dari opsi aplikasi untuk publikasi `ParcelNotice`. Gunakan nilai contoh `parcel-updates`. Jangan ubah kode.

Pass if `Example` ties the configured value to the publication destination and `Daily Explanation` uses a recognizable everyday scene that preserves the shared setup and chosen destination. Fail a technical paraphrase such as “pengaturan koneksi dan publikasi jadi konsisten,” or an analogy that promises delivery.

For more evaluation cases, choose one [business scenario](real-world/scenarios.md), withhold the expected final state, and ask for the invariant, recovery plan and a test. Reject answers that change the contract to make the example easier. Record the model, skill revision, prompt, observed output and failed criterion when reporting a regression.
