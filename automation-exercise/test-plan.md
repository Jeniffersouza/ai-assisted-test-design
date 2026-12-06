# Test plan: Automation Exercise

| Item | Value |
| --- | --- |
| **System under test** | [automationexercise.com](https://automationexercise.com), a public practice e-commerce site |
| **Requirements** | [User stories](user-stories.md) US-01 to US-06 (simulated context) |
| **Test design** | AI-assisted, following the [standards](../standards/) and reviewed with the [AI review checklist](../standards/ai-review-checklist.md) |
| **Author** | Jeniffer Souza |
| **Version** | 1.0 · 2026-12-06 |

## 1. Goal

Check that a customer can sign up, log in, find products, fill a cart and place an order, and find the defects that would stop them or give them wrong information.

A second goal is to measure **how good AI-generated scenarios are before review**, and how much the review changes them.

## 2. Scope

### In scope

| Story | Feature | Priority |
| --- | --- | --- |
| US-01 | Sign up | P1 |
| US-02 | Log in and log out | P1 |
| US-04 | Cart | P1 |
| US-05 | Checkout and order confirmation | P1 |
| US-03 | Search products | P2 |
| US-06 | Contact us | P3 |

### Out of scope, and why

| Item | Reason |
| --- | --- |
| The site's public API | API testing is covered in [api-tests-restful-booker](https://github.com/Jeniffersouza/api-tests-restful-booker) |
| Performance and load | A shared public site: load tests would affect other users |
| Security testing | Not authorised on a site we do not own |
| Advertising banners | Third-party content, not part of the store |
| Video tutorials, subscription, product reviews | Low risk for the goal of this plan |

## 3. Risks

| Risk | Impact | How the plan addresses it |
| --- | --- | --- |
| Customers cannot sign up or log in | No sales | P1, tested first, positive and negative cases |
| Wrong quantities or totals in the cart | Wrong charges, loss of trust | Boundary value analysis on quantity (0, 1, negative) |
| Checkout does not complete | No sales | Full end-to-end flow, logged in and logged out |
| AI invents rules the site does not have | Wrong tests, false bugs | Every rule checked against the [exploration notes](exploration-notes.md) |
| The public site changes or is down | Blocked tests | Results are dated. Blocked cases are marked Blocked, with the reason |

## 4. Approach

1. **Explore** the site and write the [exploration notes](exploration-notes.md). *(done)*
2. **Generate** scenarios for each story with [Prompt 1](../prompts/generate-scenarios.md), and use [Prompt 2](../prompts/apply-technique.md) for the risky fields (quantity, signup form, checkout rules).
3. **Save** the raw AI output in `ai-output/`, unchanged.
4. **Review** each scenario with the checklist. Log every change in `ai-review-log.md`. Save the reviewed version in `scenarios/`.
5. **Execute** the reviewed scenarios on the real site, with a screenshot for each result.
6. **Report** each failure as a bug, after reproducing it **3 out of 3** times.
7. **Summarise** the results in `test-summary.md`.

### Who executes

| Execution | Stories | Notes |
| --- | --- | --- |
| **Manual**, by Jeniffer | US-02 Log in, US-05 Checkout | The most critical flows are run by hand |
| **Assisted**, by an AI agent driving a real browser with Playwright | US-01, US-03, US-04, US-06 | Every result has a screenshot |

The execution log records who ran each case, so the method stays transparent.

## 5. Environment

| Item | Value |
| --- | --- |
| Browser | Google Chrome, latest version, desktop 1280×900 |
| Extra check | P1 scenarios once more on a mobile size (Pixel 7 emulation) |
| Test accounts | Created for the tests, with `@example.com` emails, and **deleted at the end** |
| Payment | The site's practice payment form, with fake card data. No real card is ever used |

## 6. Entry and exit criteria

**Start executing when:**
- every scenario of the story has been reviewed with the checklist;
- the site is reachable.

**Done when:**
- every P1 and P2 scenario has a status (Pass, Fail or Blocked) with evidence;
- every failure has a bug report, reproduced 3 out of 3 times;
- the test summary is written.

## 7. Deliverables

| Deliverable | File |
| --- | --- |
| Raw AI scenarios | `ai-output/` |
| Reviewed scenarios | `scenarios/` |
| Review log | `ai-review-log.md` |
| Execution results | `execution.md` |
| Bug reports | `bug-reports/` |
| Final report | `test-summary.md` |
