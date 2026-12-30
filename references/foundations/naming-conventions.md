# Use the words the business uses

Read a requirement, a caller and a persisted example before renaming anything. “Accepted”, “authorized”, “captured” and “settled” can be different states. Use the project's language and casing, even when the conversation is in another language.

| Ambiguous | More precise when the meaning is known |
| --- | --- |
| `Process` | `ReserveStock` for a temporary hold, `ShipOrder` for dispatch |
| `amount` | `capturedAmountInCents` if the value is stored in cents |
| `date` | `expiresAtUtc` for an instant, `billingDate` for a calendar day |
| `valid` | `canApproveRefund` for a policy decision, `hasReceipt` for a fact |
| `customers` | `overdueCustomerIds` when only identifiers are present |

For an amount of `1250`, confirm whether the screen should display 1,250 units or 12.50 units. Renaming a variable cannot convert a value. Don't invent a currency, time zone or inclusive boundary from the name alone.

Prefer a small internal rename to renaming a public field. Check serializers, case-sensitive clients, configuration keys, job payloads, stored columns and monitoring queries. Compare the same request and response before and after. A public rename is a migration, not cosmetic cleanup.
