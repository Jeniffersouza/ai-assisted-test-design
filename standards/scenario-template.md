# Scenario standard (Gherkin)

A scenario describes **one behaviour** of the system in plain language. Anyone on the team, technical or not, should understand it.

## Template

```gherkin
Feature: <Feature name>
  As a <type of user>
  I want <goal>
  So that <benefit>

  Background:
    Given <state shared by every scenario in this file>

  @<priority> @<type> @<story-id>
  Scenario: <ID> <Expected behaviour, in one sentence>
    Given <starting state>
    When <one user action>
    Then <observable result>
```

## Writing rules

| # | Rule | Bad | Good |
| --- | --- | --- | --- |
| 1 | **One behaviour per scenario.** One `When`, one clear purpose. | Register, log in, add to cart and pay | Register with valid data |
| 2 | **Declarative, not step by step.** Describe *what*, not *how*. No clicks, ids or CSS. | When I click `#submit` | When I submit the signup form |
| 3 | **The `Then` must be observable.** Something a tester can see or check. | Then it works | Then I see "Logged in as Jane" |
| 4 | **Concrete data.** Real values, not "valid data". | Given a valid email | Given the email "jane.doe@example.com" |
| 5 | **Independent.** A scenario never depends on another scenario. | Given the user from the previous test | Given a registered user |
| 6 | **The title says the expected result.** | Login test 2 | Login fails with a wrong password |
| 7 | **No assumptions about unknown rules.** If the requirement does not say it, ask or explore before writing it. | Then the password must have 8 characters | (Confirm the rule first) |

## Tags

| Tag | Meaning |
| --- | --- |
| `@p1` `@p2` `@p3` | Priority: p1 = critical path, run first |
| `@positive` `@negative` `@boundary` | Type of scenario |
| `@US-01` | The user story the scenario covers (traceability) |
| `@manual` `@executed` | How and whether it was run |

## Scenario Outline (data-driven)

Use `Scenario Outline` when the **same behaviour** is checked with different data:

```gherkin
  @p2 @negative @US-02
  Scenario Outline: LOGIN-05 Login fails with invalid credentials
    Given I am on the login page
    When I log in with "<email>" and "<password>"
    Then I see the error "Your email or password is incorrect!"

    Examples:
      | email                 | password   |
      | unknown@example.com   | Secret123! |
      | jane.doe@example.com  | wrong-pass |
```

Before using an exact message like the one above, confirm it on the real site.
