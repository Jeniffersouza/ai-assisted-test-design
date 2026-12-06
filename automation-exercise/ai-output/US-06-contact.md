<!-- Raw AI output, unchanged. Prompt: prompts/generate-scenarios.md (Prompt 1). Model: Claude Opus 5.5, in a fresh session with no access to the site or to earlier context. Generated on 2026-12-06. -->

```gherkin
@US-06
Feature: Contact us
  As a visitor,
  I want to send a message to the store,
  so that I can get help.

  Background:
    Given the visitor is on the "GET IN TOUCH" contact page

  @p1 @positive
  Scenario: CONTACT-01 Message with all fields filled is sent and a success message is shown
    Given the visitor has filled in the contact form with:
      | Name    | Jane Doe                         |
      | Email   | jane.doe@example.com             |
      | Subject | Order 1234 not delivered         |
      | Message | My order has not arrived yet.    |
    When the visitor sends the message
    Then a success message is shown

  @p2 @positive
  Scenario: CONTACT-02 Message with only email and message filled is sent and a success message is shown
    Given the visitor has filled in the contact form with:
      | Email   | jane.doe@example.com          |
      | Message | Do you ship to Portugal?      |
    And the visitor has left Name and Subject empty
    When the visitor sends the message
    Then a success message is shown

  @p1 @negative
  Scenario: CONTACT-03 Message without email is not sent and the visitor is asked to fill in the email
    Given the visitor has filled in the contact form with:
      | Name    | Jane Doe                      |
      | Subject | Order 1234 not delivered      |
      | Message | My order has not arrived yet. |
    And the visitor has left Email empty
    When the visitor tries to send the message
    Then the visitor sees "Please fill out this field." for the Email field
    And no success message is shown

  @p3 @negative
  Scenario: CONTACT-04 Empty form is not sent and the visitor is asked to fill in the email
    Given the visitor has left all contact form fields empty
    When the visitor tries to send the message
    Then the visitor sees "Please fill out this field." for the Email field
    And no success message is shown

  @p1 @negative
  Scenario Outline: CONTACT-05 Message with an invalid email "<email>" is not sent
    Given the visitor has filled in the contact form with:
      | Name    | Jane Doe                      |
      | Email   | <email>                       |
      | Message | My order has not arrived yet. |
    When the visitor tries to send the message
    Then no success message is shown
    And the contact form is still shown with Email "<email>"

    Examples:
      | email                |
      | jane.doe             |
      | jane.doe@            |
      | @example.com         |
      | jane doe@example.com |
      | jane.doe@@example.com|

  @p2 @boundary
  Scenario Outline: CONTACT-06 Message with an edge-case valid email "<email>" is sent
    Given the visitor has filled in the contact form with:
      | Email   | <email>                       |
      | Message | My order has not arrived yet. |
    When the visitor sends the message
    Then a success message is shown

    Examples:
      | email                       |
      | j@example.com               |
      | jane.doe+help@example.com   |
      | jane.doe@mail.example.co.uk |

  @p1 @negative
  Scenario: CONTACT-07 Message with empty text is not sent
    Given the visitor has filled in the contact form with:
      | Name    | Jane Doe                 |
      | Email   | jane.doe@example.com     |
      | Subject | Order 1234 not delivered |
    And the visitor has left the message text empty
    When the visitor tries to send the message
    Then no success message is shown
    And the contact form is still shown with Email "jane.doe@example.com"

  @p2 @boundary
  Scenario: CONTACT-08 Message with only spaces as text is not sent
    Given the visitor has filled in the contact form with:
      | Email   | jane.doe@example.com |
      | Message | "     "              |
    When the visitor tries to send the message
    Then no success message is shown
    And the contact form is still shown with Email "jane.doe@example.com"

  @p3 @boundary
  Scenario: CONTACT-09 Message with a single character of text is sent
    Given the visitor has filled in the contact form with:
      | Email   | jane.doe@example.com |
      | Message | ?                    |
    When the visitor sends the message
    Then a success message is shown

  @p2 @positive
  Scenario: CONTACT-10 Message with an attached file is sent and a success message is shown
    Given the visitor has filled in the contact form with:
      | Email   | jane.doe@example.com          |
      | Message | Photo of the damaged product. |
    And the visitor has attached the file "damaged-product.jpg"
    When the visitor sends the message
    Then a success message is shown

  @p2 @positive
  Scenario: CONTACT-11 Attached file name is shown on the form before sending
    Given the visitor has filled in Email "jane.doe@example.com"
    When the visitor attaches the file "invoice-1234.pdf"
    Then the file name "invoice-1234.pdf" is shown on the contact form
```

## Coverage

| Acceptance criterion | Scenarios |
|---|---|
| 1. Email is required and must be a valid address | CONTACT-03, CONTACT-04, CONTACT-05, CONTACT-06 |
| 2. A message cannot be sent without text | CONTACT-07, CONTACT-08, CONTACT-09 |
| 3. A file can be attached | CONTACT-10, CONTACT-11 |
| 4. After sending, a success message is shown | CONTACT-01, CONTACT-02, CONTACT-06, CONTACT-09, CONTACT-10 |

## Assumptions

1. Name and Subject are optional, because the page does not mark them as required (CONTACT-02).
2. Attaching a file is optional. A message can be sent without one (CONTACT-01, CONTACT-02).
3. A message that contains only spaces counts as "without text" (CONTACT-08).
4. The emails in CONTACT-05 are invalid and the emails in CONTACT-06 are valid, based on the standard email format.
5. When a message is not sent, the visitor stays on the contact form and the data they typed is kept (CONTACT-05, CONTACT-07, CONTACT-08).
6. The browser shows the file name after a file is attached (CONTACT-11). This is how a normal file input works, but I have not checked it on this page.

## Open questions

1. What is the exact text of the success message, and where does it appear (on the same page or on a new page)? I have not seen it yet.
2. Which message appears for an invalid email format? Is it a browser message (the Email field type is not confirmed) or a message from the site?
3. AC2 says a message needs text, but the Message field is not marked as required on the page. Is this checked at all, and which message does the visitor see? CONTACT-07 may find a bug.
4. Does the site reject a message that contains only spaces?
5. Which file types and what maximum file size are allowed? What happens with a file that is not allowed? Negative attachment scenarios need these rules first.
6. Is there a maximum length for Name, Subject, Message or Email? Boundary tests for the upper limits need these rules.
7. Does the form clear after a successful send, and can the visitor send another message from the same page?
8. Does the site accept emails with "+" or subdomains, as CONTACT-06 expects?
