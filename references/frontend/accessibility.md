# Accessibility: keep the next action reachable

Trace a task without a pointer. Inspect the rendered controls, accessible names, keyboard order, and what happens to focus when content changes. Reuse the project's accessible components. Prefer native buttons and links over recreating keyboard behavior with roles and key handlers.

**Example: removing a cart item.** Order 1001 has coffee, tea, and milk. Three buttons named only “Remove” are ambiguous when heard outside the row. Keep the visible word “Remove” and include the product in each accessible name, such as “Remove tea”. Use visible text where practical; an existing visually hidden text utility can supply the item name when space is tight.

After successful removal, if focus was on the disappearing control, move it to “Remove milk”. For the last row, use the previous row; for an empty cart, use the existing “Continue shopping” link. If the user has already moved elsewhere, do not steal focus. Announce “Tea removed. 2 items remain.” through a persistent `role="status"` region, not the whole list. On failure keep the row and explain the error in text, not color alone.

**Verify:** Use Tab and Shift+Tab, then Enter or Space. Check visible focus, one action per activation, and recovery after removing the final item. With a screen reader, listen for the correct button names and one update. A DOM inspection alone cannot confirm announcements.

[WAI button pattern](https://www.w3.org/WAI/ARIA/apg/patterns/button/)
