<!-- Raw AI output, unchanged. Prompt: prompts/generate-scenarios.md (Prompt 1). Model: Claude Opus 5.5, in a fresh session with no access to the site or to earlier context. Generated on 2026-12-06. -->

```gherkin
@US-01
Feature: US-01 Sign up
  As a new visitor
  I want to create an account
  So that I can buy products

  # Step 1 = "New User Signup!" form on /login
  # Step 2 = "ENTER ACCOUNT INFORMATION" page on /signup

  @p1 @positive
  Scenario: SIGNUP-01 Valid name and email open the account information page with both values pre-filled
    Given no account exists for "jane.doe@example.com"
    And the visitor is on the login and signup page
    When the visitor starts signup with name "Jane Doe" and email "jane.doe@example.com"
    Then the "ENTER ACCOUNT INFORMATION" page is shown
    And the Name field shows "Jane Doe"
    And the Email field shows "jane.doe@example.com"
    And the Email field cannot be edited

  @p2 @negative
  Scenario Outline: SIGNUP-02 Signup does not start when <missing> is empty
    Given the visitor is on the login and signup page
    When the visitor starts signup with name "<name>" and email "<email>"
    Then the visitor stays on the login and signup page
    And the "ENTER ACCOUNT INFORMATION" page is not shown

    Examples:
      | missing       | name     | email                 |
      | the name      |          | mark.lee@example.com  |
      | the email     | Mark Lee |                       |
      | both fields   |          |                       |

  @p2 @negative
  Scenario: SIGNUP-03 An email without "@" is rejected by the browser
    Given the visitor is on the login and signup page
    When the visitor starts signup with name "Ana Silva" and email "ana.silva.example.com"
    Then a message says "Please include an '@' in the email address"
    And the visitor stays on the login and signup page

  @p1 @negative
  Scenario: SIGNUP-04 An already registered email cannot start a new signup
    Given an account already exists for "registered.user@example.com"
    And the visitor is on the login and signup page
    When the visitor starts signup with name "Paul Smith" and email "registered.user@example.com"
    Then a message says the email address is already registered
    And the visitor stays on the login and signup page
    And the "ENTER ACCOUNT INFORMATION" page is not shown

  @p1 @positive
  Scenario: SIGNUP-05 An account is created with only the required fields and the user is logged in
    Given no account exists for "john.miller@example.com"
    And the visitor has started signup with name "John Miller" and email "john.miller@example.com"
    When the visitor creates the account with only these details:
      | Password      | Secret#123        |
      | First name    | John              |
      | Last name     | Miller            |
      | Address       | 12 Baker Street   |
      | Country       | India             |
      | State         | Maharashtra       |
      | City          | Mumbai            |
      | Zipcode       | 400001            |
      | Mobile Number | 9123456789        |
    Then an account creation confirmation is shown
    And the visitor is shown as logged in as "John Miller"

  @p2 @positive
  Scenario: SIGNUP-06 An account is created with all required and optional fields filled
    Given no account exists for "maria.garcia@example.com"
    And the visitor has started signup with name "Maria Garcia" and email "maria.garcia@example.com"
    When the visitor creates the account with these details:
      | Title                                     | Mrs              |
      | Password                                  | Secret#456       |
      | Date of birth                             | 15 March 1990    |
      | Sign up for our newsletter!               | checked          |
      | Receive special offers from our partners! | checked          |
      | First name                                | Maria            |
      | Last name                                 | Garcia           |
      | Company                                   | Acme Ltd         |
      | Address                                   | 45 Park Avenue   |
      | Address 2                                 | Apartment 7B     |
      | Country                                   | India            |
      | State                                     | Karnataka        |
      | City                                      | Bengaluru        |
      | Zipcode                                   | 560001           |
      | Mobile Number                             | 9876543210       |
    Then an account creation confirmation is shown
    And the visitor is shown as logged in as "Maria Garcia"

  @p1 @negative
  Scenario Outline: SIGNUP-07 The account is not created when <field> is empty
    Given no account exists for "<email>"
    And the visitor has started signup with name "Tom Brown" and email "<email>"
    When the visitor submits the account form with every required field filled except <field>
    Then the visitor stays on the "ENTER ACCOUNT INFORMATION" page
    And no account creation confirmation is shown

    Examples:
      | field         | email                          |
      | Password      | tom.brown.pwd@example.com      |
      | First name    | tom.brown.first@example.com    |
      | Last name     | tom.brown.last@example.com     |
      | Address       | tom.brown.address@example.com  |
      | State         | tom.brown.state@example.com    |
      | City          | tom.brown.city@example.com     |
      | Zipcode       | tom.brown.zip@example.com      |
      | Mobile Number | tom.brown.mobile@example.com   |

  @p3 @boundary
  Scenario: SIGNUP-08 An account is created with one-character values in every required text field
    Given no account exists for "min.values@example.com"
    And the visitor has started signup with name "M" and email "min.values@example.com"
    When the visitor creates the account with only these details:
      | Password      | a     |
      | First name    | M     |
      | Last name     | V     |
      | Address       | 1     |
      | Country       | India |
      | State         | S     |
      | City          | C     |
      | Zipcode       | 1     |
      | Mobile Number | 9     |
    Then an account creation confirmation is shown
    And the visitor is shown as logged in as "M"

  @p3 @positive
  Scenario: SIGNUP-09 Country is set to India by default on the account information page
    Given no account exists for "lucy.wong@example.com"
    And the visitor is on the login and signup page
    When the visitor starts signup with name "Lucy Wong" and email "lucy.wong@example.com"
    Then the Country field shows "India"
```

## Coverage

| Acceptance criterion | Scenarios |
|---|---|
| AC1: Signup starts with name and email | SIGNUP-01, SIGNUP-02, SIGNUP-03 |
| AC2: Registered email rejected with a clear message | SIGNUP-04 |
| AC3: Required account fields | SIGNUP-05, SIGNUP-07, SIGNUP-08 (SIGNUP-09 for Country default) |
| AC4: Optional fields | SIGNUP-05 (all optional left empty), SIGNUP-06 (all optional filled) |
| AC5: Confirmation shown and user logged in | SIGNUP-05, SIGNUP-06, SIGNUP-08 |

## Assumptions

1. The test setup can make sure an email is not registered before a scenario (delete the account or use a fresh email each run), and can create a registered account for SIGNUP-04.
2. The "Please include an '@'" message comes from the browser (Chromium wording). Other browsers may show different text.
3. There are no minimum length or format rules for the required fields, because none are given. SIGNUP-08 depends on this.
4. Country cannot be empty because it is a select with India as the default, so it is not in the SIGNUP-07 examples.
5. "Logged in as <name>" uses the name from signup step 1. The exact indicator on screen is not known yet.
6. SIGNUP-07 checks only that the user stays on the page and no confirmation is shown. The browser's message for an empty required field is not checked, because its text was not given.

## Open questions

1. What exact message is shown for an already registered email (SIGNUP-04), and where does it appear?
2. What does the page after "Create Account" show? What is the exact confirmation text, and is there a "Continue" step before the user is logged in?
3. How does the page show that the user is logged in (for example, a "Logged in as <name>" text in the header)?
4. Is the email check case-insensitive? For example, is "JANE.DOE@example.com" treated as the same as "jane.doe@example.com"?
5. Do any required fields have length or format rules (password strength, zipcode and mobile number digits only, maximum lengths)?
6. Are values made only of spaces accepted in required fields?
7. Is a partly filled date of birth (for example, only the day) accepted?
8. What are the 7 Country options, and does State or City depend on the chosen Country?
9. Does the name on the account form have to match the name entered in step 1, and can it be changed there?
10. Are the newsletter and partner-offer choices visible after the account is created, so they can be checked?
