# Before and after: keep the behavior, expose the rule

## A threshold with an existing public name

A public method named `Check` is called by an older integration. Its named argument `x` is a subtotal in whole rupiah after discounts. Renaming that argument can break a caller. Introduce a descriptive local name, not a new public contract.

**Before**

```csharp
public bool Check(decimal x) => x >= 100_000m;
```

**After, Strict**

```csharp
#region Free shipping eligibility
// Purpose           : Grant free shipping when the discounted subtotal reaches the threshold.
// Example           : Rp99,999 does not qualify; Rp100,000 qualifies.
// Daily Explanation : The shop pays delivery once the basket reaches the minimum spend.
public bool Check(decimal x)
{
    const decimal freeShippingThreshold = 100_000m;
    decimal discountedSubtotalInRupiah = x;
    return discountedSubtotalInRupiah >= freeShippingThreshold;
}
#endregion
```

With permission to change a private method and all callers, name it `QualifiesForFreeShipping` and its argument `discountedSubtotalInRupiah` instead. Check both versions at 99,999, 100,000 and 100,001. Expected results: false, true, true. Neither version calculates the discount itself.

## A status code is a contract

Here the existing payment contract explicitly defines `2` as approved. The caller passes an integer status and an amount in cents. A positive amount is required. Keep the number and the two comparisons, including the treatment of unknown statuses.

**Before**

```javascript
function canProcess(s, a) {
    return s === 2 && a > 0;
}
```

**After, Balanced**

```javascript
//#region Payment eligibility
// Purpose           : Process only approved payments with a positive amount.
// Example           : Status 2 and 1500 cents qualify; status 2 and zero cents do not.
// Daily Explanation : A cashier needs both an approved slip and money to collect.
function canProcess(status, amountInCents) {
    const approvedStatus = 2;
    return status === approvedStatus && amountInCents > 0;
}
//#endregion
```

Check status 2 with amounts −1, 0 and 1. Only 1 qualifies. Status 3 and the string `"2"` must still fail with amount 1. If the contract doesn't define status 2, ask rather than guessing. If a shared status definition exists, use it instead of duplicating the number.

## One rule in another stack

A Python service accepts positive whole-day requests up to the remaining leave balance. In **Minimal** style the two boundaries are clear without comments:

```python
def has_enough_leave(requested_days, remaining_days):
    return 0 < requested_days <= remaining_days
```

In **Educational** style, add a native comment region with the same function, then explain the counterexample outside the code:

```python
# region Leave balance
# Purpose           : Reject empty requests and requests above the remaining balance.
# Example           : With 3 days left, 3 days qualify and 4 do not.
# Daily Explanation : You can spend up to the number of coupons you still hold.
def has_enough_leave(requested_days, remaining_days):
    return 0 < requested_days <= remaining_days
# endregion
```

Zero is below the available balance, but it isn't a valid request. The first comparison rejects it. Having enough coupons does not authorize a manager's approval; that is a separate decision.
