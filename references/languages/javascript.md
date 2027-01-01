# JavaScript: keep business rules out of event handlers

Trace one action from the page entry point to the displayed result. Check the supported runtime and how adjacent files load. Keep module code in the existing module and legacy page scripts in their current scope. A small calculation does not justify a new build step, framework, or shared utility package.

For an order editor that already validates whole, nonnegative unit counts, give the calculation numbers, not input elements. Convert the field once in the named handler. Reject a blank field before conversion: treating it as zero can make an unfinished order look valid.

```javascript
//#region Units still needed
// Purpose           : Show how many ordered units cannot ship from current stock.
// Example           : Order 1001 needs 8 units. With 5 in stock, 3 are missing.
// Daily Explanation : Count the empty spaces after packing what is on the shelf.
function unitsStillNeeded(ordered, inStock) {
    return ordered > inStock ? ordered - inStock : 0;
}
//#endregion
```

Let the page's existing handler update the message as text. If stock arrives asynchronously, associate the reply with the selected item and ignore outdated results, including errors. Do not attach another listener every time the editor opens.

**Check:** For 8 ordered, stocks of 0, 8, and 10 show shortages of 8, 0, and 0. Clear the quantity: the validation message replaces the old shortage. Reopen the editor twice and confirm one change triggers one stock lookup.

## Reusable SPA components

The page coordinates work between components. Each component owns its controls, local state and cleanup. For example, Employee Index and Contract Extend can both use `createEmployeeDetail(root)` without the component knowing either page name. Keep it with Employee, not in a copy under each consumer. Use the framework's lifecycle when it already provides one.

For a Razor partial already on the page, pass its root to the factory. Don't fetch the markup again. Scope selectors and events to that instance, use unique label/control IDs, and let the parent choose which instance receives a selection. Never reach into a sibling's DOM. The owner calls `destroy()` when removing the instance. Release its listeners, timers, subscriptions and plugins, not another instance's.

Read the public calls as actions:

- `detail.load(id)` requests the employee and displays it. `fetchEmployee(id)` only makes the request.
- `detail.setData(employee)` displays supplied data without another request. Both paths use the same rendering rules. The newest input wins: `setData`, a new `load`, `reset` or `destroy` invalidates earlier work, including late errors and loading indicators.
- `detail.reset()` clears the current selection for reuse. `detail.destroy()` ends the instance. Expose only operations that callers need.

For custom fields, the parent describes the desired behavior, not selectors. `canEditSalary()` answers a permission question. `getFieldSettings()` returns the current choices. `applyFieldSettings(settings)` updates the controls. Keep visibility, enabled state, editability and required status distinct. Hide the whole field group, including its label and messages. For a control without native read-only support, choose an appropriate display or interaction pattern rather than setting an ineffective attribute.

Start with the mode and per-instance preferences. Business rules, permissions and temporary locks can restrict them, never grant additional access. After saving, recompute the settings instead of enabling every field. Decide validation and submission separately: a hidden value may still be submitted, a disabled native control is normally omitted, and omission is not the same as sending `null`. Enforce access on the server, including which values it returns.

Keep the same reading order in larger modules: component purpose and contract, configuration, private state, DOM references, lifecycle, event binding, public operations, business flow, validation, API calls, rendering, private helpers, then the returned public interface. Skip unused sections. Don't add a wrapper or a file just to fill a slot. For documentation-only work, explain the existing flow without moving code, renaming methods or changing request order.
