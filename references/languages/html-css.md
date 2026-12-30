# HTML and CSS: fix the constraint that breaks the row

Inspect the rendered markup, its actual container, and the winning styles. Compare a neighboring row in the same theme. Use the project's existing layout utilities and spacing scale before adding a scoped rule. Edit the template or component that owns the markup, not its generated output.

**Example:** In a 320 CSS pixel sidebar, customer 7's address, `bartholomew.fitzgerald@northwind-industries.example`, pushes “Edit” off screen. Keep customers in a list. Use a link for navigation to an edit page or a button for opening an editor in place. Keep the reading and keyboard order in the markup.

In a horizontal flex row, inspect which child refuses to shrink. If it is the text column, allow it to shrink with `min-width: 0`; let the address break with `overflow-wrap: anywhere` where supported. Allow the action to wrap onto another line if the label needs it. For older supported browsers, use the project's wrapping fallback. Hiding overflow on the page conceals the button and can clip its focus ring.

**Verify:** Try the long address, a missing address, and two customers whose addresses differ only at the end. At narrow and wide widths and 200% zoom, both addresses remain distinguishable, no empty separator appears, and Tab reaches a fully visible action on each row.
