# Put each explanation where readers need it

Start with the question a teammate or caller will ask. Compare existing instructions, the public contract and tests with the behavior being changed. Update the authoritative source; if the API pages are generated, edit their inputs rather than patching the output. A private rename rarely needs a README change.

**Example.** A shipping quote now uses the subtotal after discounts. A basket worth Rp120,000 with a Rp20,000 discount still qualifies for free shipping. One more rupiah of discount puts it below the threshold.

- **README:** Show how to start the existing local example, which configuration names it needs and how to recognize a successful quote. Link to the API contract instead of copying every field. Use synthetic values, never real credentials.
- **API contract:** State whether the caller sends a basket ID or an amount, who may request a quote, the currency, rounding point, inclusive threshold and actual error response for an unavailable basket. Distinguish zero shipping from a missing quote.
- **Code comment:** Explain why eligibility is checked after discounts, such as matching the amount on the paid invoice. Don't narrate the comparison or invent a policy reason.

**Check the example.** Follow the documented setup without personal settings. Compare both boundary quotes and the error response with the published examples. If policy and implementation disagree, flag the mismatch rather than silently documenting either as settled.
