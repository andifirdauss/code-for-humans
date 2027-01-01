# Explain one decision at a time

A region belongs around a cohesive unit: a calculation, handler, query or group of helpers serving the same task. Split unrelated work before labeling it. Don't nest a region for a single line inside another region. When changing an existing unit, update its explanation instead of adding a second wrapper.

## Choose the amount of explanation

- **Strict (default):** every new or changed unit has a title and the three comments below. A clear title names the business action, not the file type.
- **Balanced:** use that format for business rules, unusual constraints and non-obvious effects. Skip routine wiring and accessors.
- **Minimal:** use clear names. Comment only decisions whose rationale cannot be expressed in code. Don't strip required notices or useful existing context.
- **Educational:** use Strict, then trace a successful input and a failure in the response. Explain the analogy's limit there rather than expanding a production comment into a lesson.

| Element | Test for a useful explanation |
| --- | --- |
| Purpose | Does it say why this rule or effect exists? |
| Example | Does a concrete input, setting or event show what the actual code does? Include a boundary when helpful. |
| Daily Explanation | Can a reader picture a familiar situation without knowing the code, and does it preserve the same rule or relationship? A technical continuation or a benefit statement does not count. |

Use the conversation language unless the team language is specified. Translate titles, labels and prose naturally; retain code syntax, API names and the project's identifier language. If unclear, ask. Pad labels to the longest one so the colons align, and start extra lines under the text. Queries and database objects also describe `Result` and, when present, `Parameters` and `Data changes`; see [the query format](../languages/sql.md). No banners, customer details, live credentials or decorative symbols.

## Example: Indonesian comments in an English codebase

```csharp
#region Batas pengajuan cuti
// Tujuan                 : Batasi cuti sesuai sisa hak karyawan.
// Contoh                 : Jika tersisa 3 hari, pengajuan 3 hari boleh, tetapi 4 hari ditolak.
// Penjelasan sehari-hari : Seperti memakai kupon, kita hanya bisa menukar
//                          sebanyak kupon yang masih tersisa.
private static bool HasEnoughLeave(int requestedDays, int remainingDays)
{
    return requestedDays > 0 && requestedDays <= remainingDays;
}
#endregion
```

For an Educational answer, also trace zero days: the first condition fails, so the request is rejected even with three days available. The coupon analogy says nothing about manager approval; this method checks only the balance.

## Inside a multi-stage region

In Strict and Educational, a reader should be able to follow the workflow by reading the comments alone. Keep the three fields at the top. At each change of purpose, put one short comment at the same indentation as the block it introduces. Explain the decision, not the syntax: “Pastikan NIK hanya merujuk ke satu pegawai aktif” tells the reader more than “Ambil dua baris.” Keep the query and its rejection cases together. In Balanced, label only steps that need context; in Minimal, keep only indispensable rationale.

These consecutive blocks come from `SyncToCRM`, inside the existing region. The first selects the applicable version; the second checks the branch for **that version**, not the employee master record.

```csharp
// Dari versi approved yang berlaku hari ini, pilih yang tanggal mulainya paling akhir.
var version = bis.mEmployeeDetails.AsNoTracking()
    .Where(x => x.intEmployeeId == employee.intID && x.intRowStatus == clsGlobal.Options.INT_YES
        && x.intDocumentStatus == clsMDocumentStatusConstant.ID.APPROVED
        && x.dtStartDate < tomorrow && x.dtEndDate >= today)
    .OrderByDescending(x => x.dtStartDate).ThenByDescending(x => x.intID)
    .Select(x => new { x.intID, x.intStatusEmployeeId, x.intPositionId })
    .FirstOrDefault();
if (version == null)
    return (SyncToCRMStatus.Conflict, null, "Tidak ada versi Employee approved yang berlaku hari ini.");

// Versi terpilih harus punya tepat satu cabang utama aktif agar cabang pegawai di CRM tidak ambigu.
var branchIds = bis.mEmployeeBranches.AsNoTracking()
    .Where(x => x.intEmployeeId == version.intID && x.bitPrimary == true && x.intRowStatus == clsGlobal.Options.INT_YES)
    .Select(x => x.intBranchId).Distinct().Take(2).ToList();
if (branchIds.Count != 1)
    return (SyncToCRMStatus.Conflict, null, "Versi Employee harus punya tepat satu cabang primary aktif.");
```

When a branch changes the outcome, explain it inside the branch. For example, just before repairing a mismatched ID: `// Gunakan ID yang sudah ada di CRM agar POIN kembali terhubung tanpa membuat pegawai baru.` Keep an equivalent existing comment instead of stacking another above it.

## Example: messaging configuration

```csharp
// Purpose           : Atur koneksi dan tujuan pengiriman snapshot di satu tempat.
// Example           : Jika exchange diatur ke kanvas-snapshots, KanvasMessage dikirim ke exchange itu.
// Daily Explanation : Pegawai toko melihat satu catatan untuk tahu kantor pos
//                     mana yang harus didatangi dan di loket mana paket diserahkan.
```

The note holds both settings: which post office to visit and which counter takes the parcel. “Pengaturan koneksi jadi konsisten” describes a benefit, not an analogy. Handing over a parcel does not guarantee delivery.

## Match file syntax

| Target | Start and end | Comment prefix |
| --- | --- | --- |
| C# | `#region Title` and `#endregion` | `//` |
| JavaScript or TypeScript | `//#region Title` and `//#endregion` | `//` |
| SQL | `-- #region Title` and `-- #endregion` | `--` |
| Other languages | Follow the project's valid comment or folding convention. Use a titled comment if folding is unavailable. | Native comments only |

Never insert comments into a JSON payload, a generated artifact, output-sensitive markup or a file that forbids them. Put the same information in adjacent documentation or the response. Don't imply every editor folds these markers. See [more worked examples](../../examples/before-after/business-rules.md).
