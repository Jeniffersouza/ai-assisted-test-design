# Test design techniques

Techniques decide **which** cases are worth writing. They keep the suite small but strong, and they give the AI a clear method to follow instead of "write some tests".

The examples below are illustrative. The real rules of Automation Exercise are confirmed by exploring the site before any case is written.

## 1. Equivalence partitioning

Split the inputs into groups that the system should treat the same way. Test **one value per group**.

*Example: a quantity field that accepts 1 to 99.*

| Group | Example value | Expected |
| --- | --- | --- |
| Valid (1 to 99) | 5 | Accepted |
| Too small (below 1) | -3 | Rejected |
| Too big (above 99) | 150 | Rejected |
| Not a number | "abc" | Rejected |

**Use it for:** any input field, any list of options.

## 2. Boundary value analysis

Bugs live at the edges. Test **on each boundary and just outside it**.

*Same quantity field (1 to 99):*

| Value | Why | Expected |
| --- | --- | --- |
| 0 | Just below the minimum | Rejected |
| 1 | Minimum | Accepted |
| 99 | Maximum | Accepted |
| 100 | Just above the maximum | Rejected |

**Use it for:** numbers, lengths, dates, prices, limits.

## 3. Decision table

When the result depends on a **combination of conditions**, list every combination and the expected result.

*Example: placing an order.*

| Condition | R1 | R2 | R3 | R4 |
| --- | --- | --- | --- | --- |
| User is logged in | Yes | Yes | No | No |
| Cart has products | Yes | No | Yes | No |
| **Expected** | Checkout opens | Message: cart is empty | Asked to log in or register | Message: cart is empty |

Each column becomes one test case. Columns with the same result can be merged only if the reason is written down.

**Use it for:** business rules, permissions, forms with dependent fields.

## 4. State transition

Some features move through **states**. Test every valid move, and at least one move that should not be allowed.

*Example: a user account.*

```
Logged out --(log in)--> Logged in --(log out)--> Logged out
Logged in --(delete account)--> Deleted
Deleted --(log in)--> Error: account does not exist
```

**Use it for:** login sessions, carts, orders, accounts.

## 5. Error guessing (experience-based)

After the formal techniques, add cases from experience: empty fields, spaces only, very long text, special characters (`ç`, `ñ`, emoji), double click on submit, browser back button, refresh in the middle of checkout.

**Use it for:** the final pass, after the systematic techniques.

## Which technique for which feature

| Feature | Main techniques |
| --- | --- |
| Signup and login | Equivalence partitioning, boundary values, state transition |
| Search | Equivalence partitioning, error guessing |
| Cart | Boundary values, state transition |
| Checkout | Decision table, state transition |
| Contact form | Equivalence partitioning, error guessing |
