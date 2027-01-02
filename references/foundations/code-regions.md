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

## When to record changes

First check whether the unit's behavior changes. A rename, formatting pass or comment correction needs no entry. For a behavior change, apply the first matching rule:

1. **Previously in production:** record the change regardless of who wrote or edited the code. Use the developer's confirmation or a production deployment record identifying the deployed version. A merge, tag, staging rollout or `git blame` result alone does not prove deployment.
2. **Not released or release unknown:** record the change only if the original author and editor are both known and different. Use confirmed attribution, not a file's last committer.

Ari wrote an approval lookup that already runs in production. Ari now switches its source. Keep the original credit, update the usual fields to explain the new rule and add this note at the end of the same header:

```csharp
// Changes           : Ari switched approval lookups from Staff Directory to Master Data,
//                     effective 7 Jan 2027.
```

Use the team's language (`Perubahan` in Indonesian). If there is no header, use a single native comment above the changed unit where comments are allowed. Omit an unknown editor or effective date. Never substitute the edit or deployment date for the business effective date.

Keep one block per unit with **at most three entries**, oldest first. Count changes, not lines. If Ari revises the same change before release, update the pending entry in place relative to the deployed behavior. This does not displace an older entry.

For a new change, append an aligned entry under the same label and keep the newest three. When adding a fourth, remove the first entry and all its continuation lines. Put `Changes` on the first remaining entry. Keep the original author credit outside this limit. Don't create a second region.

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

In this fictional permit system, a visit must match exactly one approved period. The caller supplies the periods for a single permit as inclusive calendar dates. The checks use the visit date, not today's date. See [version selection](../backend/versioning-and-history.md).

```csharp
#region Pemeriksaan izin kunjungan
// Tujuan                 : Pastikan kunjungan memiliki satu periode izin yang sah.
// Hasil                  : Satu ID periode atau alasan kunjungan belum dapat diproses.
// Parameter              : periods = seluruh periode untuk satu izin.
//                          visitDate = tanggal kunjungan dalam kalender bisnis.
// Contoh                 : Izin yang berakhir 30 Juni masih berlaku untuk kunjungan 30 Juni.
// Penjelasan sehari-hari : Seperti petugas loket memeriksa tanggal pada tiket masuk.
//                          Jika ada dua tiket yang sama-sama cocok, petugas meminta klarifikasi.
private static int GetPermitPeriodId(
    IEnumerable<(int Id, DateTime Start, DateTime End, bool Approved)> periods,
    DateTime visitDate)
{
    // Pakai tanggal kunjungan agar pemeriksaan susulan tidak memakai izin hari ini.
    var day = visitDate.Date;
    var matches = periods.Where(p => p.Approved && p.Start.Date <= day && day <= p.End.Date)
                         .Take(2).ToList();
    if (matches.Count == 0)
        throw new InvalidOperationException("Tidak ada izin untuk tanggal kunjungan ini.");

    // Dua kandidat sudah membuktikan konflik. Jangan pilih salah satunya secara otomatis.
    if (matches.Count > 1)
        throw new InvalidOperationException("Periode izin bertumpang tindih.");

    return matches[0].Id;
}
#endregion
```

If a branch has a distinct purpose, explain it before the action. Keep an equivalent existing comment rather than stacking another above it.

## Example: messaging configuration

```csharp
// Purpose           : Atur koneksi dan tujuan pengiriman kabar pengantaran paket di satu tempat.
// Example           : Jika exchange diatur ke parcel-updates, ParcelNotice dikirim ke exchange itu.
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
