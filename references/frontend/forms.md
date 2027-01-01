# Forms: preserve the user's input through a failed save

For nested editors, sibling dependencies and duplicate documents, follow [complex forms](complex-forms.md) and check the [backend contract](../backend/existing-contracts.md) before choosing what to send.

Follow an existing form from its labels and field names to the request, server validation, and success response. Keep a working server post and redirect. For an enhanced form, use the project's single submit path so pressing Enter and activating Save follow the same rules. Give unrelated buttons an explicit non-submit type. Preserve the existing anti-forgery protection.

**Example:** Order 1001 requests 6 units. While the buyer edits the delivery note, stock drops to 4. A positive quantity still passes local validation. The server must check availability again when accepting the order.

On rejection, keep the quantity and note. Show “Only 4 available. Enter 4 or fewer.” beside the labeled quantity field, associate it with the field via `aria-describedby`, mark the field invalid, and focus it for this single error. Do not silently reduce the order. Clear obsolete feedback when corrected.

For asynchronous saves, capture the intended payload before disabling controls; disabled fields are omitted from native form data. Guard against repeat submission while pending and restore the action on failure. A timeout does not prove the save failed. Use the existing order lookup or deduplication mechanism before retrying.

**Verify:** Submit 6 with Enter. Check the error, focus, and unchanged note. Correct to 4 and activate Save twice quickly. Check the stored order once, including the note, and confirm only one reservation exists.
