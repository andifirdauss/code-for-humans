# Simple and Familiar Naming

Read the call as a sentence. Can a teammate tell what question it answers or what it changes without opening the function? Match the project's language and casing, even if the conversation uses another language. In English, prefer everyday verbs and the words the business uses.

## Name the decision or action

| Intent | Example at the call site | What the reader learns |
| --- | --- | --- |
| Check a fact | `isEmployeeActive(employee)`, `hasReceipt(order)` | What is true now |
| Check permission | `canEditEmployee(employee)` | Whether the action is allowed |
| Decide what to do | `shouldShowSalary(settings)`, `requiresApproval(request)` | What the rule calls for |
| Read local data | `getFieldSettings()` | No request or UI change |
| Request data | `fetchEmployee(id)` | A request, not a form update |
| Prepare a page | `loadEmployee(id)` | Fetch and display the employee |
| Choose between alternatives | `chooseApprovalLevel(request)` | Which business outcome is selected |
| Calculate a value | `CalculateRemainingLeaveDays()` | The result and its unit |
| Build or display data | `buildEmployeePayload(form)`, `fillEmployeeForm(employee)` | Prepare a submission or fill the controls |
| Change state | `applyFieldSettings(settings)`, `saveEmployee(employee)` | Update controls or save data |

These are examples, not mandatory prefixes. Prefer `if (canEditEmployee(employee))` to `if (resolveEmployeeEditability(employee))`. If the code only reads `employee.name`, use the property directly. Don't add a getter for the sake of the convention.

Avoid mechanical substitutions. `resolve`, `hydrate`, `orchestrate`, `persist` and `reconcile` can be vague in page code. Name the actual task: `fillEmployeeForm`, `initializePage` or `saveEmployee`. But keep `Promise.resolve`, framework hydration and accounting reconciliation when those are the precise operations. Don't call a write `get` or reduce a permission check to a visibility check.

## Preserve business meaning and contracts

Read the requirement, caller and a stored example. “Accepted”, “authorized”, “captured” and “settled” can be different states. `ReserveStock` means a temporary hold, not `ShipOrder`. Use `overdueCustomerIds` when only identifiers are present, `expiresAtUtc` for a known UTC instant and `billingDate` for a calendar day.

For an amount of `1250`, confirm whether the screen should display 1,250 units or 12.50 units before choosing `capturedAmountInCents`. A rename cannot convert a value. Don't infer units, time zones or inclusive boundaries from a name alone.

Apply this guidance to new identifiers. Documentation-only work leaves existing names alone. For a requested rename, prefer a private change and check callers, serializers, case-sensitive clients, configuration keys, job payloads, stored columns and monitoring queries. Compare the same request and response before and after. A public rename is a migration, not cosmetic cleanup.
