# Exploration notes

What was **seen on the real site** on 2026-12-06 (Chromium, desktop 1280×900). These notes are the input for the [prompts](../prompts/), so the AI does not have to guess fields or messages.

No account was created and no form was sent during this exploration.

## Signup and login (`/login`)

The page has two forms side by side: **Login to your account** and **New User Signup!**

| Form | Fields | Button |
| --- | --- | --- |
| Login | Email Address (required, type email), Password (required) | Login |
| Signup, step 1 | Name (required), Email Address (required, type email) | Signup |

- Login with an unknown email or a wrong password: stays on `/login` and shows **"Your email or password is incorrect!"**
- Email without `@`: the browser blocks the form ("Please include an '@' in the email address").
- Signup step 1 opens `/signup`, **ENTER ACCOUNT INFORMATION**, with:
  - Title (Mr / Mrs, optional), Name (pre-filled), Email (pre-filled, **disabled**), Password (required)
  - Date of birth: day, month, year (optional)
  - Checkboxes: newsletter, special offers (optional)
  - **ADDRESS INFORMATION**: First name, Last name, Address, Country, State, City, Zipcode, Mobile number (all required); Company and Address 2 (optional)
  - Country is a list of 7 options, with **India** selected by default

## Products and search (`/products`)

- Heading **ALL PRODUCTS**, each product card has **Add to cart**.
- Search field (placeholder "Search Product") opens `/products?search=<term>` with heading **SEARCHED PRODUCTS**.
- Search "top": 14 results (Blue Top, Winter Top, Summer White Top, ...).
- Search with no match: heading **SEARCHED PRODUCTS** and an empty list. **No "no results" message.**

## Product details (`/product_details/<id>`)

- Shows name, category, price (for example *Blue Top*, Rs. 500), quantity and **Add to cart**.
- Quantity: number field, starts at **1**, has `min="1"`, **no maximum**.
- A review form below: Your Name, Email Address, review text, **Submit**.

## Cart (`/view_cart`)

- After **Add to cart**: a modal **"Added!" / "Your product has been added to cart."** with **View Cart** and **Continue Shopping**.
- Columns: Item, Description, Price, Quantity, Total. Example: Blue Top, Rs. 500 × 3 = Rs. 1500.
- Each row has a delete button (×).
- **Proceed To Checkout** while logged out: modal **"Register / Login account to proceed on checkout."** with **Register / Login** and **Continue On Cart**.
- The empty cart shows no table and no checkout button.

## Contact us (`/contact_us`)

- Heading **GET IN TOUCH**. Fields: Name, Email, Subject, Your Message Here, file upload, **Submit**.
- **Only Email is required.** Name, subject and message are optional.
- Submitting the empty form: the browser asks to fill in the email.

## Candidate bugs (to confirm 3 of 3 before reporting)

| # | What was seen | Why it looks wrong |
| --- | --- | --- |
| 1 | Quantity **0** on the product page is accepted: "Added!", and the cart shows quantity 0, total Rs. 0 | The field has `min="1"` |
| 2 | Quantity **-2** is accepted: the cart shows quantity -2, **total Rs. -800** | A negative total in a cart |
| 3 | Search with no match shows an empty page with no message | The user cannot tell "no results" from "page did not load" |
| 4 | Contact form: name, subject and message are not marked as required | It may be possible to send a message with no text (not tried yet) |

## Not explored yet

- Checkout after login, payment and order confirmation: need a test account, which will be created (and deleted) during execution.
- Account deletion, logout, category and brand filters, review form, subscription.
