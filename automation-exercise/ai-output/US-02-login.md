<!-- Raw AI output, unchanged. Prompt: prompts/generate-scenarios.md (Prompt 1). Model: Claude Opus 5.5, in a fresh session with no access to the site or to earlier context. Generated on 2026-12-06. -->

```gherkin
Feature: US-02 Log in and log out
  As a registered user
  I want to log in and out
  So that my account and orders stay private

  Background:
    Given a registered account exists with:
      | name     | Jane Doe             |
      | email    | jane.doe@example.com |
      | password | Secret#2026          |

  @US-02 @p1 @positive
  Scenario: LOGIN-01 Valid email and password log the user in and show her name in the header
    Given Jane is logged out and on the login page
    When she logs in with email "jane.doe@example.com" and password "Secret#2026"
    Then the header shows "Logged in as Jane Doe"

  @US-02 @p1 @negative
  Scenario Outline: LOGIN-02 Wrong credentials show "Your email or password is incorrect!" - <case>
    Given Jane is logged out and on the login page
    When she logs in with email "<email>" and password "<password>"
    Then she sees the message "Your email or password is incorrect!"
    And she is still on the login page

    Examples:
      | case                         | email                | password    |
      | wrong password               | jane.doe@example.com | WrongPass#1 |
      | unknown email                | john.roe@example.com | Secret#2026 |
      | unknown email, wrong password | john.roe@example.com | WrongPass#1 |

  @US-02 @p1 @negative
  Scenario: LOGIN-03 A failed login leaves the user logged out
    Given Jane is logged out and on the login page
    When she logs in with email "jane.doe@example.com" and password "WrongPass#1"
    Then the header does not show "Logged in as Jane Doe"
    And the header still shows "Signup / Login"

  @US-02 @p2 @boundary
  Scenario Outline: LOGIN-04 An email without "@" is rejected before the form is sent - <email>
    Given Jane is logged out and on the login page
    When she tries to log in with email "<email>" and password "Secret#2026"
    Then she sees the browser message "Please include an '@' in the email address. '<email>' is missing an '@'."
    And she is still on the login page
    And she does not see the message "Your email or password is incorrect!"

    Examples:
      | email                |
      | not-an-email         |
      | jane.doe.example.com |

  @US-02 @p2 @negative
  Scenario Outline: LOGIN-05 A login with an empty required field is not sent - <case>
    Given Jane is logged out and on the login page
    When she tries to log in with email "<email>" and password "<password>"
    Then she is still on the login page
    And she does not see the message "Your email or password is incorrect!"
    And the header does not show "Logged in as Jane Doe"

    Examples:
      | case           | email                | password    |
      | empty email    |                      | Secret#2026 |
      | empty password | jane.doe@example.com |             |

  @US-02 @p1 @positive
  Scenario: LOGIN-06 Logging out returns the user to the login page
    Given Jane is logged in as "jane.doe@example.com"
    When she logs out
    Then she is on the login page
    And she sees the "Login to your account" form

  @US-02 @p1 @positive
  Scenario: LOGIN-07 Logging out hides the account links
    Given Jane is logged in as "jane.doe@example.com"
    When she logs out
    Then the header does not show "Logged in as Jane Doe"
    And the header does not show the account links
    And the header shows "Signup / Login"
```

## Coverage

| Acceptance criterion | Scenarios |
|---|---|
| AC1: Valid login, the header shows "Logged in as <name>" | LOGIN-01 |
| AC2: Wrong password or unknown email shows the error, user stays logged out | LOGIN-02 (3 examples), LOGIN-03 |
| AC3: Email without "@" is rejected before the form is sent | LOGIN-04 (2 examples). LOGIN-05 is related: required fields, from your notes |
| AC4: Logout returns to the login page and hides the account links | LOGIN-06, LOGIN-07 |

## Assumptions

1. A test account for Jane Doe / jane.doe@example.com / Secret#2026 exists or is created before the tests, for example through signup or an API. The data is only an example.
2. "<name>" in "Logged in as <name>" is the name given at signup, so here it is "Jane Doe". I have not seen this header yet.
3. "Stays logged out" can be checked like this: "Logged in as ..." is not in the header and "Signup / Login" is still shown. Before login I saw "Signup / Login" in the header. I have not seen whether it disappears after login.
4. "The login page" means /login with the "Login to your account" form.
5. LOGIN-05 is based only on the "required" fields in your notes. It checks only what we can see: the form is not sent and no error shows. It does not check the browser's wording, because that text was not given.
6. The text of the browser message in LOGIN-04 follows the pattern you saw. It can be different in other browsers or languages.

## Open questions

1. What does the header show after a successful login? Which links are the "account links" (for example logout, delete account), and what are they called? LOGIN-07 needs this list.
2. What is the logout link called, and where is it? I have not seen it yet.
3. Does "Signup / Login" disappear from the header after login and come back after logout?
4. Are emails case-insensitive? For example, should "JANE.DOE@EXAMPLE.COM" log in?
5. Are passwords case-sensitive? For example, should "secret#2026" fail?
6. Are spaces at the start or end of the email or password trimmed?
7. Which other badly formed emails should be rejected (for example "@example.com", "jane.doe@")? What message should each one show? Only the "missing @" message was given.
8. After logout, should the browser Back button or a direct URL still show account or order pages? This matters for the "orders stay private" goal, but no acceptance criterion covers it.
9. Is there a limit on failed login attempts (lockout or captcha)?
10. What should the page show when a field is empty? No message was given for required fields.
