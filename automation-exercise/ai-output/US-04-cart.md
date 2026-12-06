<!-- Raw AI output, unchanged. Prompt: prompts/generate-scenarios.md (Prompt 1). Model: Claude Opus 5.5, in a fresh session with no access to the site or to earlier context. Generated on 2026-12-06. -->

```gherkin
Feature: US-04 Cart
  As a shopper
  I want to add products to a cart and change it
  So that I can buy several items at once

  # AC1 - Add from product list or product page

  @p1 @positive @US-04
  Scenario: CART-01 Product added from the product list appears in the cart
    Given the shopper's cart is empty
    And the shopper is on the product list
    When the shopper adds "Blue Top" to the cart from the product list
    Then the message "Your product has been added to cart." is shown
    And the cart contains "Blue Top"

  @p1 @positive @US-04
  Scenario: CART-02 Product added from the product page with the default quantity appears in the cart with quantity 1
    Given the shopper's cart is empty
    And the shopper is on the product page of "Blue Top"
    When the shopper adds the product to the cart without changing the quantity
    Then the message "Your product has been added to cart." is shown
    And the cart contains "Blue Top" with quantity 1

  # AC2 - Quantity on the product page is at least 1

  @p3 @positive @US-04
  Scenario: CART-03 Product page shows a starting quantity of 1
    Given the shopper is on the product list
    When the shopper opens the product page of "Blue Top"
    Then the page shows the name "Blue Top"
    And the page shows the price "Rs. 500"
    And the quantity shows 1

  @p2 @boundary @US-04
  Scenario: CART-04 Quantity 1 is accepted on the product page
    Given the shopper's cart is empty
    And the shopper is on the product page of "Blue Top"
    When the shopper adds "Blue Top" to the cart with quantity 1
    Then the message "Your product has been added to cart." is shown
    And the cart contains "Blue Top" with quantity 1

  @p1 @boundary @US-04
  Scenario: CART-05 Quantity 0 is rejected and the product is not added
    Given the shopper's cart is empty
    And the shopper is on the product page of "Blue Top"
    When the shopper tries to add "Blue Top" to the cart with quantity 0
    Then the message "Your product has been added to cart." is not shown
    And the cart is still empty

  @p1 @negative @US-04
  Scenario Outline: CART-06 Negative quantity <quantity> is rejected and the product is not added
    Given the shopper's cart is empty
    And the shopper is on the product page of "Blue Top"
    When the shopper tries to add "Blue Top" to the cart with quantity <quantity>
    Then the message "Your product has been added to cart." is not shown
    And the cart is still empty

    Examples:
      | quantity |
      | -1       |
      | -10      |

  # AC3 - Cart shows price, quantity and total

  @p1 @positive @US-04
  Scenario Outline: CART-07 Cart shows the total as price times quantity <quantity>
    Given the shopper's cart contains "Blue Top" with quantity <quantity>
    When the shopper opens the cart
    Then the "Blue Top" row shows the price "Rs. 500"
    And the "Blue Top" row shows the quantity <quantity>
    And the "Blue Top" row shows the total "<total>"

    Examples:
      | quantity | total    |
      | 1        | Rs. 500  |
      | 2        | Rs. 1000 |
      | 3        | Rs. 1500 |

  # AC4 - Remove a product and the cart updates

  @p1 @positive @US-04
  Scenario: CART-08 Removing the only product leaves the cart empty
    Given the shopper's cart contains "Blue Top" with quantity 3
    And the shopper is on the cart page
    When the shopper removes "Blue Top" from the cart
    Then "Blue Top" is no longer listed in the cart
    And the cart shows no product table
    And the "Proceed To Checkout" option is not shown

  # AC5 - Empty cart shows no checkout button

  @p1 @negative @US-04
  Scenario: CART-09 Empty cart shows no checkout button
    Given the shopper's cart is empty
    When the shopper opens the cart
    Then the cart shows no product table
    And the "Proceed To Checkout" option is not shown

  @p2 @positive @US-04
  Scenario: CART-10 Cart with a product shows the checkout button
    Given the shopper's cart contains "Blue Top" with quantity 1
    When the shopper opens the cart
    Then the "Proceed To Checkout" option is shown
```

## Coverage

| Acceptance criterion | Scenarios |
|---|---|
| AC1: Add from the product list or the product page | CART-01, CART-02 |
| AC2: Quantity at least 1; 0 and negative numbers rejected | CART-03, CART-04, CART-05, CART-06 |
| AC3: Cart shows price, quantity and total (price × quantity) | CART-07 (also CART-02, CART-04 for quantity) |
| AC4: Remove a product, and the cart updates | CART-08 |
| AC5: Empty cart shows no checkout button | CART-09, CART-08, CART-10 (the opposite case) |

## Assumptions

1. A shopper who is not logged in can use the cart. The notes do not mention logging in.
2. "Blue Top" always costs Rs. 500 during the test run.
3. "Rejected" means the product is not added: no "Added!" modal appears and the cart stays empty. The site's exact rejection behaviour is not known (see Open questions 1 and 2).
4. The step "Given the shopper's cart contains ..." can be set up for each scenario on its own, in a fresh session, so the scenarios stay independent.

## Open questions

1. When the quantity is 0 or negative, what does the shopper see? Is there an error message, and what does it say? Or does the browser just block the field? Then steps for this message can be added to CART-05 and CART-06.
2. Can the shopper type 0 or a negative number in the quantity field at all, or does the field stop it? This decides how CART-05 and CART-06 are automated.
3. Is there a maximum quantity? If yes, what is it and what message appears above it? This is needed for an upper boundary test.
4. How are decimal numbers (for example 1.5), empty values and text in the quantity field handled?
5. When a product is added from the product list, is the quantity always 1?
6. If the same product is added twice, does the quantity go up in one row, or is a second row added?
7. Which other product, with its price, can be used as test data? It is needed to test a cart with several products (AC3: "each product") and removing one product while others stay (AC4).
8. Does the cart show a grand total for all items? If yes, where, and should it change after a product is removed?
9. Does the empty cart show a message (for example "Cart is empty")? What is the exact text? It would give CART-08 and CART-09 a clearer check.
10. Does the cart keep its contents after a page reload, or in a new session?
