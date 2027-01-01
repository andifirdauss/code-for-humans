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
