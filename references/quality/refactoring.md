# Change the structure without changing the result

Name the part readers struggle to follow. Trace its callers and note what they can observe: returned values, exceptions, saved records and when external calls happen. If the task asks for clearer names, don't turn it into a redesign.

**Example.** An invoice method validates an order, calculates the amount due, saves it and emails a receipt. The calculation is buried between database calls. For order 1001, two active units at Rp10,000 and one cancelled unit at Rp5,000 produce Rp20,000. Capture that example and the existing empty-order behavior before moving code.

Extract the calculation as a small function of the lines it needs. Keep validation, saving and notification in their original order. Preserve when rounding happens: rounding each line can differ from rounding the sum. Leave the existing public entry point intact. One calculation doesn't need a service interface, a factory or a new project.

**Check the boundary.** Compare old and new totals, including fractional discounts. Verify the saved amount matches the receipt and that a failed save still sends no receipt. If the old method unexpectedly charges for cancelled lines, report the discrepancy. Changing the charge needs an explicit business decision and a separate regression case, not a silent change inside a refactor.
