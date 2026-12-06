# User stories

> **Simulated context.** Automation Exercise has no public requirements. These stories are written as if a product team had asked QA to test the site. They are based on the [exploration notes](exploration-notes.md) and on common e-commerce rules. Where a story expects something the site does not do, that difference is a finding, and it is confirmed before any bug is reported.

## US-01 Sign up

**As a** new visitor, **I want** to create an account, **so that** I can buy products.

**Acceptance criteria**
1. Signup starts with a name and an email address.
2. An email that is already registered cannot be used again, and a clear message is shown.
3. The account form requires: password, first name, last name, address, country, state, city, zipcode and mobile number.
4. Title, date of birth, company, second address line and the two newsletter checkboxes are optional.
5. After the account is created, a confirmation is shown and the user is logged in.

## US-02 Log in and log out

**As a** registered user, **I want** to log in and out, **so that** my account and orders stay private.

**Acceptance criteria**
1. Valid email and password log the user in, and the header shows "Logged in as <name>".
2. A wrong password or an unknown email shows "Your email or password is incorrect!" and the user stays logged out.
3. An email without `@` is rejected before the form is sent.
4. Logging out returns the user to the login page and hides the account links.

## US-03 Search products

**As a** shopper, **I want** to search products by name, **so that** I find what I want quickly.

**Acceptance criteria**
1. Searching a term shows "SEARCHED PRODUCTS" and only products whose name matches the term.
2. The search is not case sensitive ("TOP" and "top" give the same results).
3. A term with no match shows a clear "no products found" message.

## US-04 Cart

**As a** shopper, **I want** to add products to a cart and change it, **so that** I can buy several items at once.

**Acceptance criteria**
1. A product can be added from the product list or from the product page.
2. On the product page, the quantity is at least 1. Zero or negative quantities are rejected.
3. The cart shows each product with its price, quantity and total (price × quantity).
4. A product can be removed from the cart, and the cart updates.
5. An empty cart shows no checkout button.

## US-05 Checkout

**As a** shopper, **I want** to pay for my cart, **so that** I receive my products.

**Acceptance criteria**
1. A visitor who is not logged in is asked to register or log in before checkout.
2. The checkout page shows the delivery address of the account and the order summary.
3. The order is placed only after the payment details are filled in.
4. After payment, a confirmation that the order was placed is shown.

## US-06 Contact us

**As a** visitor, **I want** to send a message to the store, **so that** I can get help.

**Acceptance criteria**
1. The email is required and must be a valid address.
2. A message cannot be sent without text.
3. A file can be attached.
4. After sending, a success message is shown.

## Traceability

| Story | Main risk | Priority |
| --- | --- | --- |
| US-01 Sign up | No new customers | P1 |
| US-02 Log in | Customers locked out, or account not private | P1 |
| US-05 Checkout | No sales | P1 |
| US-04 Cart | Wrong totals | P1 |
| US-03 Search | Products hard to find | P2 |
| US-06 Contact us | Support requests lost | P3 |
