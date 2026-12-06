<!-- Raw AI output, unchanged. Prompt: prompts/generate-scenarios.md (Prompt 1). Model: Claude Opus 5.5, in a fresh session with no access to the site or to earlier context. Generated on 2026-12-06. -->

```gherkin
Feature: Search products
  As a shopper,
  I want to search products by name,
  so that I find what I want quickly.

  Background:
    Given the shopper is on the products page with the heading "ALL PRODUCTS"

  @p1 @positive @US-03
  Scenario: SEARCH-01 Searching a term opens the searched products page
    When the shopper searches for "top"
    Then the heading "SEARCHED PRODUCTS" is shown
    And the page address is "/products?search=top"

  @p1 @positive @US-03
  Scenario: SEARCH-02 Searching "top" shows the 14 matching products
    When the shopper searches for "top"
    Then 14 products are shown
    And the products shown include:
      | product name         |
      | Blue Top             |
      | Winter Top           |
      | Summer White Top     |
      | Madame Top For Women |
      | Fancy Green Top      |

  @p1 @negative @US-03
  Scenario: SEARCH-03 Searching "top" shows only products whose name contains the term
    When the shopper searches for "top"
    Then every product name shown contains "top", ignoring upper and lower case

  @p2 @positive @US-03
  Scenario: SEARCH-04 Searching a full product name shows that product
    When the shopper searches for "Blue Top"
    Then the heading "SEARCHED PRODUCTS" is shown
    And "Blue Top" is in the products shown
    And every product name shown contains "Blue Top", ignoring upper and lower case

  @p1 @boundary @US-03
  Scenario Outline: SEARCH-05 Searching "<term>" gives the same 14 results as "top"
    When the shopper searches for "<term>"
    Then the heading "SEARCHED PRODUCTS" is shown
    And 14 products are shown
    And the products shown include:
      | product name         |
      | Blue Top             |
      | Winter Top           |
      | Summer White Top     |
      | Madame Top For Women |
      | Fancy Green Top      |

    Examples:
      | term |
      | TOP  |
      | Top  |
      | tOp  |

  @p1 @negative @US-03
  Scenario: SEARCH-06 Searching a term with no match shows a "no products found" message
    When the shopper searches for "xyzqwe"
    Then the message "no products found" is shown
    And no product is shown
```

## Coverage

| Acceptance criterion | Scenarios |
|---|---|
| AC1: "SEARCHED PRODUCTS" heading and only matching products | SEARCH-01, SEARCH-02, SEARCH-03, SEARCH-04 |
| AC2: Not case sensitive ("TOP" = "top") | SEARCH-05 (plus SEARCH-03, which ignores case when it checks names) |
| AC3: No match shows a clear "no products found" message | SEARCH-06 |

## Assumptions

1. "Name matches the term" means the product name **contains** the term, ignoring case. I based this on the "top" results, such as "Madame Top For Women".
2. The catalogue stays the same during testing, so "top" keeps returning exactly 14 products.
3. No product name contains "xyzqwe".
4. "no products found" is a placeholder for the message, because the user story gives no exact wording. See Open question 1.
5. You can start a search from /products, and the result is the same however the shopper submits it (for example, the button or the Enter key).

## Open questions

1. What is the exact text of the no-match message, and where does it appear? Is it there today at all? Your notes describe only searches that found products, so please check on the site that this feature exists before running SEARCH-06.
2. When nothing matches, does the page still show the heading "SEARCHED PRODUCTS"?
3. What should happen with an empty search? Does it show an error, show all products, or do nothing?
4. What should happen with a search of only spaces, or a term with spaces before or after it (for example " top ")? Are the spaces trimmed?
5. Is there a minimum or maximum length for the search term? Does a single character such as "t" return results?
6. How are special characters handled (for example "%", "&", "'" or "<script>")? Are they safe, encoded in the page address, and shown correctly on the page?
7. Does the search look only at the product name, or also at the category or brand? For example, does "Women" return products that do not have "Women" in their name?
8. Does a search with several words, such as "Blue Top", look for the exact phrase or for any of the words?
9. After a search, does the search field still show the term the shopper typed?
10. If someone opens /products?search=top directly, does it give the same results as searching from the field?
