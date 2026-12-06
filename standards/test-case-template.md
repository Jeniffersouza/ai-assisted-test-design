# Test case standard

A scenario says **what** to check. A test case says **exactly how** to check it, so that any tester gets the same result.

## Template

| Field | Description | Example |
| --- | --- | --- |
| **ID** | Area prefix + number | `LOGIN-03` |
| **Title** | Expected behaviour, in one sentence | Login fails with a wrong password |
| **Story** | The user story it covers | `US-02` |
| **Priority** | P1 critical · P2 important · P3 nice to have | P1 |
| **Type** | Positive · Negative · Boundary | Negative |
| **Technique** | How the case was designed (see [techniques](test-design-techniques.md)) | Equivalence partitioning |
| **Preconditions** | State before the first step | A registered account exists |
| **Test data** | Exact values used | `jane.doe@example.com` / `wrong-pass` |
| **Steps** | Numbered actions, one per line | 1. Open /login 2. Fill in the email 3. ... |
| **Expected result** | What must happen, observable | Error message is shown, the user stays logged out |
| **Actual result** | Filled in during execution | |
| **Status** | Not run · Pass · Fail · Blocked | |
| **Evidence** | Screenshot or link | `evidence/LOGIN-03.png` |
| **Executed by / on** | Who, when, browser | Jeniffer · 2026-12-10 · Chrome |

## Priority guide

| Priority | Use when | Example |
| --- | --- | --- |
| **P1** | A failure blocks a sale, a sign-up, or exposes data | Checkout, login |
| **P2** | A failure hurts the experience but has a workaround | Search, filters |
| **P3** | Cosmetic or rare | Footer links |

## Status rules

- **Pass**: the actual result matches the expected result exactly.
- **Fail**: it does not. Every failure gets a bug report and a link from the test case.
- **Blocked**: the case could not run (for example, the site is down). Write the reason.
- A case is never marked Pass or Fail without evidence.
