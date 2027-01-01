# One business document, many editors

Start with the [actual backend contract](../backend/existing-contracts.md). The example here uses one nested detail response and a single JSON save. Don't impose that transport on a project with different persistence boundaries.

## Who owns each change?

A travel request owns trips, trips own stops, and stops own bookings. An expense **refers to** a stop but belongs to the request. Removing a stop doesn't imply deleting an expense. Document each important dependency in the nearest common parent's header: source, dependent, effect, confirmation and when it runs. For example, “Changing a trip's destination can invalidate expense rates. Check affected expenses when the trip is applied.”

Keep one authoritative business value per document. Collections manage their rows, editors work on one record, and the nearest shared owner coordinates siblings through explicit methods and events. Don't read a sibling's DOM or mutable state. Keep tabs, expanded rows, loading indicators and modal state local. Scope listeners, requests, working copies and timers per [component instance](../languages/javascript.md#reusable-spa-components), even when two tabs show the same ID. Check server concurrency separately. Expose only actions the component supports, including restore only where allowed.

## Load, edit and cancel

1. Load the nested document once. Populate available choices and references before restoring selections. Supply existing data via `setData(data)` instead of re-fetching current master data. Distinguish initial load, reset and restoration from a user change. Don't fire destructive change handlers, mark the form dirty or erase historical choices during setup.
2. Give each nested modal an isolated working copy of just its editable subtree. A shallow copy of a parent still shares nested arrays. Keep the original row's identity. Save inside the modal means `applyChanges()` to its immediate parent only. Outside dependencies wait until the owning editor applies. Cancel at any level discards all changes still inside that copy, even if a deeper dialog accepted them. Reserve `saveForm()` for persistence.
3. For stacked dialogs use the project's supported dialog lifecycle. Keep focus in the top dialog, handle Escape only there, restore focus to the opener and release only the closing instance's handlers, scroll lock and pending work. A late response must not update a reopened editor. Apply the same editing boundaries to inline, tab and expandable-row editors; don't silently submit an open working copy.
4. On a dependent change, find affected rows by stable identity. Explain what will be kept, recalculated, cleared, blocked or marked invalid. Confirm before changing other data; cancellation preserves the original selection and dependents. Recheck the impact after awaiting confirmation and ask again if it changed. Apply one coherent local change. Updating choices alone must not simulate a user edit. Process dependencies in order, avoid cycles and duplicate requests, and ignore stale results.

**Example:** change a booking from two nights to three, apply the booking and stop, then cancel the trip. The request still has two nights, the expense still references the same stop, and no write was sent. Applying the trip instead should cause one impact check for affected expenses, not one per nested event.

## Validate and save

- Separate page mode, document status and pending action. Workflow is optional. Where supported, draft may allow missing details that submit rejects. Recheck permissions, transitions and references on the server. Recompute field settings after a lock ends; a parent preference cannot override a restriction. Distinguish hiding, disabling, read-only display, validation, clearing a value and including it in a payload.
- Validate fields, rows, collections and cross-references for the requested action. Return an actionable message and a stable path through the affected records. Open the relevant tab, expand the row and focus the field. Don't use array positions as identity after sorting.
- Build a contract-shaped payload, not a dump of UI state. `getRowsForDisplay()` may omit persisted removals that `getRowsForSave()` must include. Discard a removed unsaved row only after resolving dependencies and checking the contract. Never send an unloaded collection as empty. Don't infer deletion from expiry.
- Assign each new row one stable temporary key. Prefer UUIDs for a new contract; preserve negative IDs or other schemes already in use. Scope keys so related collections and nested dialogs cannot collide. Reject duplicate keys, missing references and foreign document IDs. A key does not authorize access.
- In a manual backend save, validate ownership first. Save referenced parents before dependents, map temporary keys to database IDs in the request's scope, and update internal links before committing. JSON property order does not define save order. Use a single transaction for changes that must succeed together. Preserve input on rejection. If the outcome is unknown, reconcile before retrying; don't report a refresh failure as a failed save.

## Copy a document without linking it to the original

1. Determine which business records are eligible. Allocate fresh IDs for the new document and all owned descendants. Keep a mapping by entity type and original stable identity. Preserve valid shared master references. Don't mutate the original.
2. Rewrite internal links through the completed map, including references to siblings appearing later in the payload. If the target was excluded, block or request a replacement rather than retaining an old link. Reset numbering, initial workflow state, approval decisions and audit metadata. Check rights and copy policy for attachments before reusing any file.

For example, a copied expense must refer to the **copied stop**, even if expenses appear first. Verify the original stays unchanged, both documents can be edited independently and a missing target fails before any durable write. No global event bus, deep watcher or field-level audit log is required solely because a form is nested.
