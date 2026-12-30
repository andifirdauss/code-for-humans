# TypeScript: preserve what a field means

Read the effective compiler settings, the API contract, and a nearby caller before choosing a type. Reuse generated request types without editing generated files. In a mixed JavaScript and TypeScript project, type the boundary you touch rather than converting neighboring screens or changing project-wide strictness.

**Example: editing a credit limit.** Customer 7 has a limit of 500,000 rupiah. The update endpoint leaves an omitted limit alone, treats `null` as removing the cap, and treats `0` as blocking credit. With strict null checks, `creditLimit?: number | null` expresses the three choices. Build the request from the user's edit intent. Omit the property for an untouched field; do not rely on assigning `undefined` or on a truthiness check. Zero is a deliberate choice.

For untrusted input, start with `unknown` and narrow it using the existing decoder or a small runtime check. An assertion such as `as CustomerUpdate` cannot validate a response. Check that a numeric limit is finite and meets the endpoint's unit and range rules. Do not add a schema library for one field.

**Verify:** Inspect the outgoing body and reopen the saved record. Editing only the name preserves 500,000, clearing the cap shows unlimited credit, and saving zero still blocks credit. A malformed value must not silently remove the cap.

[TypeScript handbook: narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
