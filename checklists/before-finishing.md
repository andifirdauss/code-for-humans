# Before finishing

- [ ] Trace the requested outcome from caller to observable result. Compare the unchanged contract with the original, including errors, permissions, rounding and order of effects.
- [ ] Exercise a representative success, the boundary that changes the result and the most relevant failure or retry. Check affected callers using the project's normal focused checks.
- [ ] For UI work, operate the changed flow in its target surface. For data changes, use isolated data and confirm the final stored state. A screenshot cannot establish database correctness.
- [ ] For joins, give the [1× and 5× assessment](../references/database/query-growth.md), including estimated versus measured costs. Check results for missing children, duplicate totals, page boundaries, N+1 calls and changes between reads.
- [ ] For an existing query or database object that only needed documentation, compare both versions without comments and with whitespace collapsed outside literals. They must match. Report suspected query problems separately.
- [ ] Check new output for secrets and private records. Ensure retries, logging and diagnostics cannot introduce a second business effect.
- [ ] Check the technical example against the code. Read the daily analogy on its own: it must show the same rule in a familiar nontechnical situation, not repeat the example or just name a benefit. Keep the selected language and region style. Remove unrelated edits, obsolete branches, unnecessary wrappers and misleading comments, not validation, recovery or audit behavior.
- [ ] Update user-facing documentation when setup, inputs or outcomes changed. Don't claim that an example was run if it was only inspected.
- [ ] Return the result, checks actually run, unresolved risks and any decision the developer still needs to make. Separate pre-existing issues from the requested change.

If a check is unavailable, name the missing prerequisite and the specific behavior left unverified. A passing build does not demonstrate that duplicate requests are safe.
