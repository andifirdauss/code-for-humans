# code-for-humans

**`code-for-humans`** is a coding assistant skill for writing, refactoring, and reviewing C#, JavaScript, and SQL. It helps teammates understand the business rule behind a piece of code, see a concrete example, and know what to watch for when changing it.

The skill follows your project's naming, folders, libraries, and versions. It also asks the assistant to flag unsafe patterns rather than repeat them, even when they appear throughout the codebase.

[Read the skill](SKILL.md) · [Browse the library checklist](references/library.md) · [License](LICENSE)

## Quick start

1. Copy [SKILL.md](SKILL.md) and the [references](references/) directory into a folder named `code-for-humans` in your assistant's skills directory. The location depends on your assistant. Keep the files together so the skill can load its library checklist.
2. Open the project you want to work on. Name the file or feature, describe the business rule, and say whether you want a review or an edit.
3. Ask the assistant to use `code-for-humans`. For example:

   > Use code-for-humans to review `OrderService.cs`. Check whether cancelled items count toward the invoice total. Explain the risk with a sample order. Don't edit any files.

If your assistant only accepts files as context, attach `SKILL.md` directly. Include `references/library.md` for library setup or review.

## What changes in practice?

Consider a checkout rule: a customer gets free shipping when the subtotal reaches 100,000 rupiah. The exact threshold matters. A reviewer should be able to tell whether an order of **exactly** 100,000 qualifies.

**Before**

```csharp
public bool Check(decimal x) => x >= 100_000m;
```

**After**

```csharp
#region Free shipping eligibility
// Purpose: Decide whether the order subtotal qualifies for free shipping.
// Example: A subtotal of Rp99,999 does not qualify. Rp100,000 qualifies.
// Daily Explanation: A shop covers delivery as soon as your basket reaches the minimum spend.
public bool QualifiesForFreeShipping(decimal subtotalInRupiah)
{
    const decimal freeShippingThreshold = 100_000m;
    return subtotalInRupiah >= freeShippingThreshold;
}
#endregion
```

Both versions include the threshold. The second names the decision, makes the currency explicit, and gives a reviewer two boundary cases to check.

## How regions work

Each region covers **one purpose**. If a method calculates a total, saves an order, and sends a notification, separate those responsibilities before adding regions. Don't wrap every statement in its own region.

| Part | Question it answers |
| --- | --- |
| Title | What business task is this? |
| Purpose | Why does this code exist? |
| Example | Given these values, what should happen? |
| Daily Explanation | How would you explain the same rule to a beginner? |

Titles and comments follow the language you use in the conversation unless you specify your team's comment language. Identifiers follow the existing codebase. For example, you can ask in Indonesian and keep English method names:

> Gunakan `code-for-humans` untuk merapikan `CalculateInvoiceTotal`. Tulis penjelasan dalam bahasa Indonesia. Pertahankan nama method dan perilaku saat daftar item kosong.

## What the skill checks

| Area | Review focus |
| --- | --- |
| C# | Business names, early returns, small methods, and LINQ that teammates can debug. |
| JavaScript, jQuery, Bootstrap | Named handlers, safe display of server data with `.text()`, and reuse of existing Bootstrap classes. |
| SQL Server, PostgreSQL, Oracle | Confirmed dialect, explicit columns, meaningful aliases, and parameterized input. |
| Message brokers and background jobs | Lost messages, duplicate processing, and whether retrying an operation is safe. |
| SignalR | Who is authorized to receive an update and which fields they need. |
| Logging and Dapper | Useful diagnostics without secrets, parameterized queries, and explicit expectations about returned rows. |

For library work, the [library checklist](references/library.md) covers each area separately. The skill asks the assistant to check the installed version and license before proposing code, and to avoid adding or upgrading dependencies unless requested.

## Prompts to try

### Write a query

> Use `code-for-humans` to write a SQL Server query for one customer's orders, newest first. Return only the order ID, order date, and customer name. Use `@CustomerId` as the input.

### Refactor an existing screen

> Use `code-for-humans` to simplify the customer list's jQuery handler. Keep the current Bootstrap layout and error message. Treat customer names as plain text, even if they contain HTML.

### Review failure handling

> Use `code-for-humans` to review the payment confirmation handler. What happens if the same confirmation arrives twice? Report data-loss or double-credit risks first. Don't change the implementation.

## Before merging

- Check the example against the actual code, especially boundary values and failure paths.
- Confirm the change stays within the requested scope. Report unrelated problems separately, starting with security and data-loss risks.
- Run the relevant tests. A region explains the intended behavior; it doesn't verify it.

## License

[Apache License 2.0](LICENSE)
