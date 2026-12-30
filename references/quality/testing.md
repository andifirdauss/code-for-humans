# Test the rule where it can fail

Find the project's nearest tests and the source of the expected business result. A regression test is a case that catches a previous bug, not a separate test framework. Put it at the smallest level that reproduces the mistake.

**Example.** Free shipping starts at Rp100,000 after discounts. A customer reports paying shipping at exactly the threshold.

- **Unit:** Give the eligibility rule net subtotals of Rp99,999, Rp100,000 and Rp100,001. Expect no, yes and yes. Write the expectations as facts, not a copy of the production comparison.
- **Integration:** If the rule already passes, follow the checkout path. Seed a basket of Rp120,000 with a Rp20,000 discount in an isolated store. Submit checkout and reload the order. Both the response and saved record should show zero shipping. Increase the discount by Rp1 in a separate case and expect the configured fee. This catches checkout passing the gross amount instead of the net amount.

Use a fixed discount validity window and controlled clock. Give parallel cases independent records and clean them up even on failure. Keep the real calculation and persistence in the integration test; replace an external payment call at its boundary.

When running checks, establish that the regression fails for the reported reason before the fix and passes afterward. A setup failure proves nothing about shipping.
