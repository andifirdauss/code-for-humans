# Twelve business rules to practice on

These are fictional contracts, not universal policies. Use one as a prompt, replace the assumptions with the project's actual rules, and compare the proposed result to the observable checks. Do not copy production records into a worked example.

## 1. E-commerce: a discount changes delivery eligibility

Shipping is free at 100,000 rupiah **after** discounts. A basket of 110,000 with a 10,000 coupon qualifies. A coupon of 10,001 leaves 99,999 and does not. The screen and checkout must use the same subtotal. Recalculate after removing the coupon and verify that the submitted receipt matches the final quote. A refund uses the recorded purchase terms rather than today's campaign.

## 2. Finance: reconcile a settlement

A provider reports gross receipts of 700 and fees of 12 in settlement S17. The expected deposit is 688 in the same currency. A deposit of 687 leaves a discrepancy of 1, not a match. Import the statement twice. Verify one settlement, one open discrepancy and no additional payment. A corrected statement needs an explicit revision trail.

## 3. Banking: an ambiguous transfer

A transfer T8 moves 30 from account A (90) to B (10) with no fee. Once committed the balances are 60 and 40. Simulate a lost response after commit. Look up T8 or retry using the same approved operation identity; never mint a fresh transfer to resolve uncertainty. Check the sum remains 100 **and** exactly one debit and one credit exist. An amount of 35 under T8 is a conflict, not a retry.

## 4. Inventory: reserve the last units

The warehouse has five units of SKU-8. Two buyers each request four. At most one reservation can succeed; exactly one unit remains available if one succeeds. Coordinate the two attempts at the write boundary. Replay the winning reservation and expire it twice. Availability returns to five, never nine. Distinguish on-hand stock from unexpired holds when reconciling a physical count.

## 5. Human resources: leave and payroll

A worker has three days of leave. A three-day request is eligible; a four-day request is not. Under this policy only approval consumes leave. Submit a duplicate approval after a slow response. Verify one deduction, a balance of zero and one approved absence in payroll. A rejected request must not change the attendance record.

## 6. Procurement: an approval threshold

Purchases of 5,000 or more need two distinct approvers, neither the requester. At 4,999 one independent approval is enough. Test exactly 5,000, a repeated action by the first approver and a price change after approval. Under this policy the changed amount requires fresh approval. No purchase order goes to the vendor before the correct approvals exist.

## 7. Logistics: late tracking events

Parcel P4 was delivered at 15:00. An in-transit scan recorded at 13:00 arrives at 16:00. Keep both events for audit, but the current status remains delivered. Replaying the delivered event must not send another confirmation. Handle an authorized correction separately rather than treating every new arrival as a correction.

## 8. Healthcare: one appointment slot

Two patients request the same clinician's 09:30 slot on the same local date. Accept one booking and return an unavailable result to the other caller without revealing the patient's name. A clinician at another clinic may still have an independent 09:30 slot. Verify the losing caller sees no private booking data in the response, live updates or logs.

## 9. Education: distinguish absent from zero

An enrolled student's first two grades are 80 and 0. Their third assignment is not graded. Under a graded-only average the result is 40. A student with no graded work sees “not graded”, not zero. Check the export and the screen; dropping zeroes would incorrectly report 80. A non-enrolled student must not see another student's record.

## 10. Manufacturing: a bill of materials changes

Work order W3 uses revision A: three bolts and two washers per unit. Four units consume 12 bolts and eight washers. Revision B now requires four bolts per unit. Reopening W3 must still show 12 bolts unless an explicit revision change was approved. Interrupt completion after the first material update. Check that recovery cannot double-issue bolts or mark a partial order complete.

## 11. SaaS: tenant-specific subscriptions

Tenants A and B each have a subscription numbered 42. A changes from Basic to Pro. Fetch both subscriptions before and after the change to exercise warm caches. A sees Pro and B stays Basic. Check the next invoice and renewal notification for both tenants. A request from A for B's subscription must be denied even when the numeric ID matches.

## 12. Enterprise: a revoked approval

A manager opens travel request R6 while authorized. Their role is revoked before they press Approve. Recheck policy at submission, deny the change and preserve the pending request. The audit trail records the actor, request reference, time and denied outcome without copying private travel details. Verify that a later authorized approver can still decide R6.

## Evaluate a proposed solution

Ask for the invariant, the exact boundary and a failure that a happy-path test misses. Check the proposed observable outcome against the case before accepting code. For a payment timeout, “retry three times” is incomplete: a lost response cannot tell the caller whether the payment happened. For a tenant boundary, a correctly filtered screen is insufficient evidence of server-side authorization.
