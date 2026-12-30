# Find the first wrong value

Write down the expected result, the reported result and the conditions that separate failing cases from working ones. Accept the report. Use existing traces and a small synthetic example to distinguish possible causes, not to make the user prove the symptom again.

**Example.** A shop's June 1 sales report omits order 1001, paid at 00:15 local time. The receipt is correct. Compare the stored payment instant, the report's time bounds and its returned IDs before inspecting the export formatting.

At UTC+07:00 the payment was May 31 at 17:15 UTC. If the query starts at June 1 at 00:00 UTC, it drops the first seven local hours. A trace showing order 1001 already in the query result would rule out this explanation; follow that ID into the export instead.

When the bounds are wrong, derive both local midnights using the shop's configured time zone, convert each to UTC and include the start but exclude the end. Don't shift every stored payment or hardcode seven hours.

**Check the cause.** Include payments at midnight and 00:15. Exclude one just before midnight and one at the next midnight. Across two adjacent reports each payment must appear exactly once. Report the evidence, the fix and any remaining uncertainty separately.
