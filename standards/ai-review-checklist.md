# Review checklist for AI-generated scenarios

AI output is a **first draft**, never the final version. Every generated scenario goes through this checklist before it is used.

## Checklist

### 1. Truth: does it match the real system?

- [ ] Every rule in the scenario exists in the requirement or was seen on the site. Nothing is invented (for example, a password rule nobody asked for).
- [ ] Exact texts (error messages, button labels) were checked on the site.
- [ ] Pages and fields mentioned actually exist.

### 2. Quality: does it follow the [scenario standard](scenario-template.md)?

- [ ] One behaviour per scenario, with one `When`.
- [ ] Declarative steps: no clicks, ids or CSS.
- [ ] The `Then` is observable and specific.
- [ ] Concrete test data.
- [ ] The title states the expected result.

### 3. Coverage: what is missing?

- [ ] Every acceptance criterion of the story has at least one scenario.
- [ ] Negative cases exist, not only the happy path.
- [ ] Boundaries were tested where there are limits ([techniques](test-design-techniques.md)).
- [ ] Error guessing cases were considered: empty, spaces, long text, special characters.

### 4. Value: is every scenario worth keeping?

- [ ] No duplicates (two scenarios that check the same thing with different words).
- [ ] No scenarios that only test the browser or a third-party tool.
- [ ] The priority is right: critical paths are P1.

## Logging the review

Every change is written in the project's `ai-review-log.md`, so the before and after are visible. Format (the rows are examples):

| Scenario | Problem found | Category | Action |
| --- | --- | --- | --- |
| LOGIN-04 | Assumed a minimum password length that the site does not have | Invented rule | Removed |
| CART-02 | Missing case: quantity 0 | Missing coverage | Added CART-06 |

**Categories:** Invented rule · Wrong text · Missing coverage · Duplicate · Vague step · Wrong priority · Not testable.

The numbers from this log (for example, "30% of the generated scenarios needed a fix") go into the final report.
