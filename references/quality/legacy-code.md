# Migrate one caller at a time

Start with the smallest boundary that contains the requested change. Inventory consumers beyond the current source tree: scheduled imports, older deployments, exported files and support scripts. Use representative, sanitized examples to capture existing behavior, including omissions and errors. A surprising result is evidence, not necessarily a requirement.

**Example.** A nightly settlement export represents Rp12,500 as the text `"12500"`. A new reconciler needs a numeric amount. The old importer reads columns by position and rejects extra columns. Even appending a field would break it.

Keep the original export intact. If both consumers must run together, publish a separately named version with explicit currency and amount units. Derive both files from the same settlement records. Compare row IDs, counts and totals for batch 42, including a refund of Rp500. A sale of Rp12,500 and that refund must net Rp12,000 in both formats.

Run the new reader without posting settlements first. Switch one scheduled consumer and ensure only one path posts each batch. Before reverting, reconcile any partial postings; restarting the old importer blindly could pay twice.

Retire the old format only after all consumers have moved and the agreed rollback window has closed. For a private helper with one caller, change both together instead of maintaining two versions.
