# Bootstrap: match the page's components and behavior

Bootstrap supplies styles and interactive components, like a kit of matching parts. Start with the [library guide](../library.md). Compare the lockfile, layout imports, and assets actually loaded. Keep distribution notices in CSS and JavaScript. Reuse the installed theme and utilities before adding scoped CSS. A static list needs no modal script; a single spacing fix on a non-Bootstrap page does not justify loading Bootstrap.

**Example: edit customer 7.** A button looks correct but does nothing. Check the modal plugin and trigger together before adding a click handler:

- On Bootstrap 4.6, load the project's compatible jQuery before Bootstrap JavaScript. Match `data-toggle="modal"` with `data-target="#editCustomer7"`.
- On Bootstrap 5.3, use `data-bs-toggle="modal"` and `data-bs-target="#editCustomer7"`. Do not add jQuery for this modal.

Give the dialog a unique matching ID and reference its visible title with `aria-labelledby`. Use a non-submit trigger. If an existing component already opens the dialog, keep that one owner instead of adding a second trigger mechanism or bundle. Render customer names as text.

**Verify:** Press Enter on Edit. One dialog opens for customer 7. Tab and Shift+Tab stay inside. With normal dismissal enabled, Escape closes it and focus returns to Edit. Reopen for customer 8; check the title, values, and absence of extra backdrops.

[4.6 modal](https://getbootstrap.com/docs/4.6/components/modal/) · [5.3 modal](https://getbootstrap.com/docs/5.3/components/modal/) · [License](https://getbootstrap.com/docs/5.3/about/license/)
