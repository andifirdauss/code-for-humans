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
| Example | Can a reader plug in the values and get this result? Include a boundary when helpful. |
| Daily Explanation | Does the everyday comparison preserve the decision, not just sound familiar? |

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

## Match file syntax

| Target | Start and end | Comment prefix |
| --- | --- | --- |
| C# | `#region Title` and `#endregion` | `//` |
| JavaScript or TypeScript | `//#region Title` and `//#endregion` | `//` |
| SQL | `-- #region Title` and `-- #endregion` | `--` |
| Other languages | Follow the project's valid comment or folding convention. Use a titled comment if folding is unavailable. | Native comments only |

Never insert comments into a JSON payload, a generated artifact, output-sensitive markup or a file that forbids them. Put the same information in adjacent documentation or the response. Don't imply every editor folds these markers. See [more worked examples](../../examples/before-after/business-rules.md).
