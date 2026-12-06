<!-- Raw AI output, unchanged. Prompt: prompts/generate-scenarios.md (Prompt 1). Model: Claude Opus 5.5, in a fresh session with no access to the site or to earlier context. Generated on 2026-12-06. -->

Here are the US-05 Checkout scenarios: 9 in total, built only from the story and your notes.

```gherkin
@US-05
Feature: US-05 Checkout
  As a shopper,
  I want to pay for my cart,
  so that I receive my products.

  # ---------- AC1: logged-out visitor must register or log in ----------

  @p1 @negative
  Scenario: CHECKOUT-01 Logged-out visitor is asked to register or log in before checkout
    Given Jane is not logged in
    And her cart contains 1 "Blue Top"
    When she proceeds to checkout from her cart
    Then she sees the "Checkout" dialog with the message "Register / Login account to proceed on checkout."
    And she is offered the options "Register / Login" and "Continue On Cart"
    And the checkout page is not shown

  @p3 @negative
  Scenario: CHECKOUT-02 Logged-out visitor who continues on the cart stays on the cart with the products unchanged
    Given Jane is not logged in
    And her cart contains 1 "Blue Top"
    And she was asked to register or log in when proceeding to checkout
    When she chooses to continue on the cart
    Then the cart page is shown
    And her cart still contains 1 "Blue Top"

  @p2 @negative
  Scenario: CHECKOUT-03 Logged-out visitor who chooses to register or log in is taken to the login and registration page
    Given Jane is not logged in
    And her cart contains 1 "Blue Top"
    And she was asked to register or log in when proceeding to checkout
    When she chooses to register or log in
    Then the login and registration page is shown

  # ---------- AC2: checkout page shows delivery address and order summary ----------

  @p1 @positive
  Scenario Outline: CHECKOUT-04 Checkout page shows the delivery address of the logged-in account
    Given a shopper is logged in as "<email>"
    And the delivery address of that account is "<address>"
    And the cart contains 1 "Blue Top"
    When the shopper proceeds to checkout from the cart
    Then the checkout page shows the delivery address "<address>"

    Examples:
      | email                  | address                          |
      | jane.doe@example.com   | 12 Baker Street, London, NW1 6XE |
      | john.smith@example.com | 45 Elm Road, Manchester, M1 2AB  |

  @p1
  Scenario Outline: CHECKOUT-05 Checkout order summary shows each product with its price, quantity and total
    Given Jane is logged in as "jane.doe@example.com"
    And her cart contains <quantity> "<product>" at a price of <price> each
    When she proceeds to checkout from her cart
    Then the order summary shows "<product>" with price <price>, quantity <quantity> and total <total>

    @positive
    Examples: Typical quantity
      | product  | price | quantity | total |
      | Blue Top | 500   | 2        | 1000  |

    @boundary
    Examples: Smallest quantity
      | product  | price | quantity | total |
      | Blue Top | 500   | 1        | 500   |

  @p2 @positive
  Scenario: CHECKOUT-06 Checkout order summary lists every product in the cart
    Given Jane is logged in as "jane.doe@example.com"
    And her cart contains 1 "Blue Top" and 1 "Men Tshirt"
    When she proceeds to checkout from her cart
    Then the order summary lists "Blue Top"
    And the order summary lists "Men Tshirt"

  # ---------- AC3: order placed only after payment details are filled in ----------

  @p1 @negative
  Scenario: CHECKOUT-07 Order is not placed when no payment details are filled in
    Given Jane is logged in as "jane.doe@example.com"
    And she is on the payment step for an order of 1 "Blue Top"
    When she confirms the payment without filling in any payment details
    Then the payment step is still shown
    And no order confirmation is shown

  # ---------- AC3 + AC4: payment completed, confirmation shown ----------

  @p1 @positive
  Scenario: CHECKOUT-08 Order confirmation is shown after paying with complete payment details
    Given Jane is logged in as "jane.doe@example.com"
    And she is on the payment step for an order of 1 "Blue Top"
    When she pays with these details:
      | name on card     | Jane Doe            |
      | card number      | 4111 1111 1111 1111 |
      | CVC              | 123                 |
      | expiration month | 12                  |
      | expiration year  | 2030                |
    Then a confirmation that the order was placed is shown

  @p2 @negative
  Scenario: CHECKOUT-09 Order confirmation is not shown before the shopper reaches payment
    Given Jane is logged in as "jane.doe@example.com"
    And her cart contains 1 "Blue Top"
    When she proceeds to checkout from her cart
    Then the checkout page is shown
    And no order confirmation is shown
```

## Coverage

| Acceptance criterion | Scenario IDs |
|---|---|
| 1. A visitor who is not logged in is asked to register or log in before checkout | CHECKOUT-01, CHECKOUT-02, CHECKOUT-03 |
| 2. The checkout page shows the account's delivery address and the order summary | CHECKOUT-04, CHECKOUT-05, CHECKOUT-06 |
| 3. The order is placed only after the payment details are filled in | CHECKOUT-07, CHECKOUT-08, CHECKOUT-09 |
| 4. After payment, a confirmation that the order was placed is shown | CHECKOUT-08 |

## Assumptions

1. Test accounts "jane.doe@example.com" and "john.smith@example.com" exist and have the delivery addresses given in CHECKOUT-04.
2. The products "Blue Top" (price 500) and "Men Tshirt" are available in the shop. These are test data, not confirmed catalogue values.
3. On the order summary, a line's total is price × quantity (CHECKOUT-05).
4. The order summary uses the same information as the cart page (Item, Description, Price, Quantity, Total).
5. "Continue On Cart" closes the dialog and leaves the cart as it was (CHECKOUT-02).
6. "Register / Login" opens a login and registration page (CHECKOUT-03). I have not seen this.
7. The checkout page and the payment step are separate steps, and you confirm payment with a single action (CHECKOUT-07, CHECKOUT-08, CHECKOUT-09).
8. The payment fields are name on card, card number, CVC, expiration month and expiration year. I have not seen the form, so this needs confirming.
9. "4111 1111 1111 1111" is accepted as a test card.

## Open questions

1. What exactly does the checkout page show for a logged-in user? Which address fields, and which columns in the order summary?
2. Does the order summary show an overall order total? If so, is it the sum of the line totals, and are there extra costs such as delivery or tax?
3. What are the payment form fields, and which are required?
4. What validation messages appear when a payment field is empty or invalid (wrong card number length, bad CVC, expiry date in the past)? I need these to write field-level negative and boundary scenarios.
5. What is the exact text of the order confirmation, and on which page does it appear?
6. Where does "Register / Login" lead? After logging in, does the user come back to the cart or the checkout, and is the cart kept?
7. What happens with an empty cart? Is "Proceed To Checkout" available, and what is shown?
8. Is there a maximum quantity per product? This would be the upper boundary for CHECKOUT-05.
9. Can the shopper change the delivery address during checkout, or is it always the account address?
10. After the order is placed, is the cart emptied?
