---
name: code-for-humans
description: Use when writing, cleaning up, or reviewing C#, JavaScript, jQuery, Bootstrap, SQL, or library setup code (message brokers, SignalR, background jobs, logging, Dapper) so that people can read it easily.
---

# Human-readable code

Write for the teammate who has to fix this code six months from now.
The examples show a style; they are not templates to copy as they are.

## Working with existing code
- Follow its conventions: naming, folder structure, formatting, libraries, and versions.
- Do not copy its problems, even if they are everywhere: SQL concatenated from input, credentials in code, empty `catch`, duplicated code, methods doing too many things, meaningless names, useless abstractions.
- Do not treat one file as the project standard. Compare several files.
- Write new code properly. Do not rewrite old code unless asked.
- If you find problems in old code, report them briefly with the risk. Put security and data loss first.
- If the fix would differ a lot from the project's pattern, ask first.

## Principles
- Choose the most straightforward way. Use newer language features only when they make the code clearer.
- Names state intent using business terms, not `data`, `result`, or `temp`. Use the language the project already uses for names.
- Do not add interfaces, layers, or helpers without a real reason.
- Use early returns to reduce nested `if`.
- Comments explain why, not what the line already says. No emoji or banners.
- Use `try/catch` only when something can be done about the error.
- Do only what was asked.

## Code regions
Wrap every block of code that has one purpose in a region, with a title and these three lines:
- `Purpose:` what the block is for.
- `Example:` one real case with concrete values, matching what the code actually does.
- `Daily Explanation:` the same idea as an everyday situation, so a beginner can follow.

These may run over several lines when that makes the explanation clearer. Start each extra line with the comment marker and indent it. Do not pad: stop once a beginner would understand. Never include real customer data or secrets.

```csharp
#region Save and publish order
// Purpose: Save the order and its message in one transaction.
// Example: Andi places order 1001. The order row and the "order.created"
//          message are committed together. If saving fails, neither is kept.
// Daily Explanation: A shop assistant writes the sale in the ledger and
//          prepares the delivery note in one go. If the sale is cancelled,
//          the note is thrown away too, so the courier never picks up
//          a parcel that was not sold.
// ... code ...
#endregion
```
- C#: `#region Title` ... `#endregion`
- JavaScript: `//#region Title` ... `//#endregion`
- SQL: `-- #region Title` ... `-- #endregion`
- One region, one purpose. Do not wrap single lines on their own inside an existing region.
- A region does not fix a long method. If a method does several things, split it into methods first.
- Update the title and purpose when the code changes.

## Language of explanations
- Write region titles, `Purpose`, `Example`, `Daily Explanation`, and other comments in the developer's language: the one they use in the conversation, or the one their team already uses in comments if they say so.
- It can be any language. The English text in these examples only shows the format; do not copy its language.
- If it is unclear which language to use, ask.
- Keep technical terms, library names, and code syntax as they are.
- Names in code still follow the project's existing naming language.

## C#
Short LINQ is fine. If it is hard to read or debug, split it or use `foreach`.

Avoid:
```csharp
var r = o?.Items?.Where(x => x.A && x.Q > 0).Sum(x => x.P * x.Q) ?? 0m;
```

Better:
```csharp
#region Invoice total
// Purpose: Sum the price of all active items in an order.
// Example: 2 x 10,000 (active) + 1 x 5,000 (inactive) = 20,000.
// Daily Explanation: A cashier adds up your groceries and skips the item you cancelled.
public decimal CalculateInvoiceTotal(Order order)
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

## JavaScript, jQuery, Bootstrap
- Stay with jQuery and Bootstrap; do not add another framework.
- Give long handlers a name.
- Show server data with `.text()`; do not concatenate it into HTML.
- Use built-in Bootstrap classes before writing your own CSS.

```javascript
//#region Customer list
// Purpose: Load customers from the API and show them, or show an error.
// Example: The API returns Andi and Budi, so two rows appear.
// Daily Explanation: A receptionist reads the guest list onto a board, or posts a notice if the list is missing.
function showCustomers(customers) {
    const $list = $("#customerList").empty();

    customers.forEach(function (customer) {
        $("<li>")
            .addClass("list-group-item")
            .text(customer.name)
            .appendTo($list);
    });
}

function showLoadError() {
    $("#errorMessage")
        .text("Failed to load customers.")
        .removeClass("d-none");
}

function loadCustomers() {
    $.getJSON("/api/customers")
        .done(showCustomers)
        .fail(showLoadError);
}
//#endregion
```

## SQL (SQL Server, PostgreSQL, Oracle)
- Confirm the dialect first.
- List column names, avoid `SELECT *`. Aliases must be meaningful.
- One clause per line. Use a CTE when it makes the steps clearer.
- Always pass input as parameters: `@CustomerId` in SQL Server and Npgsql, `:CustomerId` in Oracle.

```sql
-- SQL Server

-- #region Customer orders
-- Purpose: Get one customer's orders, newest first.
-- Example: CustomerId 7 returns Andi's orders, latest on top.
-- Daily Explanation: Looking through one person's shopping receipts, newest first.
SELECT orders.OrderId,
       orders.OrderDate,
       customers.CustomerName
FROM Orders AS orders
INNER JOIN Customers AS customers
    ON customers.CustomerId = orders.CustomerId
WHERE orders.CustomerId = @CustomerId
ORDER BY orders.OrderDate DESC;
-- #endregion
```

## Libraries
Before writing library code, read the matching section in [references/library.md](references/library.md).

- Use the library the project already has. Do not add or upgrade one unless asked.
- Check the installed version and its license. Match the API to that version's documentation.
- Group registrations so `Program.cs` stays short.
- One handler per message. One hub per feature area.
- Do not wrap a library API in your own abstraction until you need it.
- Connection strings and credentials come from configuration.
- Add retry and outbox only when needed. Say so if messages could be lost or duplicated.
- SignalR: do not send sensitive data to `Clients.All`; use a user or group.

## Before finishing
Reread it: would another developer understand it without an explanation? In the code you wrote, remove anything that does not change behaviour when deleted.
