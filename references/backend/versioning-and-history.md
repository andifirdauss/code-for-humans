# Versioning/Historical and effective dates

Ask the developer when designing a master or when the policy is unclear: **“Does this master use Versioning/Historical, direct updates, or both? Which fields belong to each?”** A version number may identify an import batch or concurrency check, not business history. Follow [existing read and write paths](existing-contracts.md) before changing anything. The defaults below are for a new versioned design, not authority to migrate existing data.

## Keep different decisions separate

- **Edit existing** corrects the permitted fields on a specified version without changing its identity. Check ownership, permissions, source-system restrictions and whether the period is still editable. A period that includes today may start in the past. That is not permission to backdate a new version. Closed history is protected unless a correction is authorized. Confirm exceptions for current or future periods.
- **Create new version** starts from the authorized source version. Copy the complete eligible business subtree with fresh identities at every owned level. Remap internal references, including sibling links. Keep the master identity and valid external references. Don't copy shared header data into every version or inherit approvals, audit fields or deleted records as new active facts. Verify whether the server copies children or expects the caller to supply them. See [copying a document](../frontend/complex-forms.md#copy-a-document-without-linking-it-to-the-original).
- **Delete, deactivate, expire, schedule deactivation, cancel, revoke and restore** are distinct operations. Determine the meaning of each row marker, business status, approval state and period separately. A parent ending next month can still be eligible today. Its children may keep their row markers permanently, even after expiry. Never cascade status from ownership alone.

## Publish a calendar-date version

For a new master with inclusive calendar dates, approved periods for the same business key must not overlap. Close the preceding version on **the new effective date minus one calendar day**. Do this at approval when approval is required, otherwise at the authoritative save. A draft or rejection must not prematurely close an approved period.

1. Identify the business key, business time zone, reference date and stored precision. Reject new backdated starts unless explicitly allowed. Confirm whether future starts and insertion between existing periods are allowed. Never invent an open-ended sentinel or silently extend a closed period across a gap.
2. Within the same transaction, protect the affected key against competing publications using the project's concurrency mechanism. Read the latest committed periods again. Validate the **proposed final timeline**, excluding the edited row itself. Reject equal starts, reversed periods and overlaps, including with an already scheduled successor. Don't silently truncate another future version. For inclusive dates, two intervals intersect when each starts on or before the other's end. Handle open ends per contract.
3. Persist the allowed previous end, new version, copied children and approval transition atomically. On failure leave the prior version usable. A conflicting approval must be revalidated, not blindly retried. Check the resulting timeline through the relevant consumer.

For exclusive ends or timestamps, use the project's exact boundary convention instead. Never subtract a day from an exclusive timestamp or fabricate a last millisecond. If existing code intentionally keeps overlapping physical ranges and selects by priority, report the difference before changing it. Choosing the newest row is not proof of uniqueness.

**Example:** a permit currently covers January through December. A successor starts July 1. A pending or rejected proposal leaves December 31 unchanged. Approval makes June 30 the last day of the old permit. An inspection on June 30 uses the old version, one on July 1 uses the new one. Neither operation deletes the original permit's location records.

## Choose the right historical value

Maintenance may show the latest version, including a future one. A transaction needs the version valid on its confirmed reference date, which may be the transaction, posting, approval or payroll date rather than today. An existing document may display a retired master value that cannot be newly selected. Never clear it merely because a dropdown omits it. Don't substitute a current lookup for a stored historical selection.

| Stored reference | Question to settle |
| --- | --- |
| Master ID | Should later master corrections be visible in old documents? |
| Version ID | Must this exact revision be shown, even after a new version is published? |
| Master ID and date | Which clock, boundary, status and ambiguity rule determine the version? |
| Snapshot or mixed data | Which facts must remain as agreed, and who authorizes a correction? |

Avoid snapshots by default. Preserve contractual amounts, required legal evidence and other intentionally frozen values. Distinguish a historical change from a data correction. Changing future writes, repairing stored history and regenerating reports are separate decisions.

**Check:** first and last day, day before and after, a missing period, two candidates, a future successor, rejection, concurrent approvals and a failed child write. Verify a scheduled closure does not invalidate an earlier transaction. For a conflict, [report both risks](../quality/code-review.md#business-impact-and-risk-reporting) before changing behavior.
