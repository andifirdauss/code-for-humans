# Moving files without trusting their names or size

Trace an upload through proxy limits, request parsing, temporary storage and the download authorization check. Buffer small, bounded files when simpler. For large transfers, stream in chunks like unloading a truck one crate at a time. Streaming the request won't help if a parser later loads the entire workbook.

**Example.** Tenant 7 imports 80,000 product rows with a 25 MiB upload limit. Count actual bytes even without a declared length. Write under a generated key in private quarantine. Verify the allowed format using its parser, scan according to policy, and delete abandoned or rejected files.

- **CSV:** agree on encoding, delimiter and headers. Parse quoted multiline fields. For spreadsheet exports, neutralize untrusted formula-like cells; CSV quoting alone is insufficient.
- **Excel:** use a forward-only reader where supported. Bound expanded bytes, rows and cell lengths; reject unsupported macros. Preserve product code `0042` as text.
- **PDF:** use for fixed-layout output, not row exchange. Check page breaks, fonts and totals with a multipage sample.

Stage rows in batches of 500. If imports are all-or-nothing, publish only after every row validates. Recheck ownership on download, set a safe attachment name and stream the authorized object.

**Verify.** Fail row 79,999: report its row and field, leave live products unchanged. Cancel an upload and check cleanup. Confirm tenant 8 cannot download the file.

[ASP.NET Core uploads](https://learn.microsoft.com/en-us/aspnet/core/mvc/models/file-uploads) · [Open XML spreadsheets](https://learn.microsoft.com/en-us/office/open-xml/spreadsheet/how-to-parse-and-read-a-large-spreadsheet) · [OWASP CSV injection](https://community.owasp.org/attacks/CSV_Injection)
