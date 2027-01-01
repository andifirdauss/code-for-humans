# jQuery: refresh a customer list safely

jQuery selects page elements and handles requests, like a receptionist updating a guest board. Follow the [library guide](../library.md). Check the loaded script and its license header. Use one Ajax-capable build before this handler; the slim build omits Ajax. On a page owned by another renderer, use its request and rendering conventions instead.

Here the page has a Bootstrap list, a hidden error message, and an endpoint returning an array of customers with string names. Keep the request counter local to this list. A newer refresh supersedes both outcomes of an older one.

```javascript
//#region Customer list
// Purpose           : Show customers or the latest load error.
// Example           : A retry returns Andi and Budi, replacing the error with two rows.
// Daily Explanation : The receptionist uses only the newest guest list.
let latestLoad = 0;

function loadCustomers() {
    const load = ++latestLoad;

    function showCustomers(customers) {
        if (load !== latestLoad) return;
        $("#errorMessage").addClass("d-none").empty();
        const $list = $("#customerList").empty();

        customers.forEach(function appendCustomer(customer) {
            $("<li>").addClass("list-group-item")
                .text(customer.name)
                .appendTo($list);
        });
    }

    function showLoadError() {
        if (load !== latestLoad) return;
        $("#errorMessage").text("Failed to load customers.").removeClass("d-none");
    }

    $.getJSON("/api/customers").done(showCustomers).fail(showLoadError);
}
//#endregion
```

Bind once to the existing refresh action. Failure keeps the last good rows. Verify a late failure cannot undo a newer success, an empty array clears the rows, and `<b>Andi</b>` appears literally. Never interpolate names into HTML.

[Requests](https://api.jquery.com/jQuery.getJSON/) · [Text](https://api.jquery.com/text/) · [Builds](https://jquery.com/download/) · [License](https://jquery.com/license/)
