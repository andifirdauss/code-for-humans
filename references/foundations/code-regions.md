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

Use the conversation language unless the team language is specified. Translate titles, labels and prose naturally; retain code syntax, API names and the project's identifier language. If unclear, ask. Extra lines start with the comment marker and indentation. No banners, customer details, live credentials or decorative symbols.

## Example: Indonesian comments in an English codebase

```csharp
#region Batas pengajuan cuti
// Tujuan: Batasi cuti sesuai sisa hak karyawan.
// Contoh: Jika tersisa 3 hari, pengajuan 3 hari boleh, tetapi 4 hari ditolak.
// Penjelasan sehari-hari: Seperti memakai kupon, kita hanya bisa menukar
//     sebanyak kupon yang masih tersisa.
private static bool HasEnoughLeave(int requestedDays, int remainingDays)
{
    return requestedDays > 0 && requestedDays <= remainingDays;
}
#endregion
```

For an Educational answer, also trace zero days: the first condition fails, so the request is rejected even with three days available. The coupon analogy says nothing about manager approval; this method checks only the balance.

## Example: messaging configuration

```csharp
// Purpose: Atur koneksi dan tujuan pengiriman snapshot di satu tempat.
// Example: Jika exchange diatur ke kanvas-snapshots, KanvasMessage dikirim ke exchange itu.
// Daily Explanation: Pegawai toko melihat satu catatan untuk tahu kantor pos
//     mana yang harus didatangi dan di loket mana paket diserahkan.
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
