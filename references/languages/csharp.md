# C# that shows the business rule

Check the project's language version, nullable context and callers. Here a missing order or item collection means zero. If missing items mean an incomplete load elsewhere, surface that error instead. In a nullable-enabled project, express optional inputs with `?` rather than suppressing warnings with `!`.

```csharp
#region Invoice total
// Purpose           : Total active items with positive quantities. Missing order or items means zero.
// Example           : 2 x 10,000 (active) + 1 x 5,000 (inactive) = 20,000.
// Daily Explanation : A cashier adds the groceries you kept and skips cancelled items.
public decimal CalculateInvoiceTotal(Order? order)
{
    if (order?.Items == null)
    {
        return 0m;
    }

    decimal invoiceTotal = 0m;

    foreach (var item in order.Items)
    {
        if (item.IsActive && item.Quantity > 0)
        {
            invoiceTotal += item.Price * item.Quantity;
        }
    }

    return invoiceTotal;
}
#endregion
```

Verify the example, empty and missing inputs, and an active quantity of −1 that must not reduce this total. Confirm the business treats returns separately before applying that filter elsewhere.

Use short LINQ queries when the intent reads directly. Prefer a loop when individual decisions need inspection. Don't enumerate a deferred query twice or copy it into a list just to sum it.

Choose generic collections by behavior: `List<T>` for ordered entries with duplicates, `HashSet<T>` for unique membership, `Dictionary<TKey, TValue>` for lookup by key. Don't deduplicate invoice lines by product ID. Introduce a generic method only when the rule truly spans types. Reserve extension methods for reusable operations that read naturally on the receiver, not hidden database calls.

[Nullable references](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references) · [LINQ execution](https://learn.microsoft.com/en-us/dotnet/standard/linq/deferred-execution-lazy-evaluation)
