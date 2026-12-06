# ai-assisted-test-design

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Test design standards for writing test scenarios with AI, reviewed by a human.** The standards are applied to [Automation Exercise](https://automationexercise.com), a public e-commerce site built for testing practice.

> 🚧 Work in progress.

## The idea

AI can write many test scenarios in seconds. Many of them are vague, repeated, or wrong. This project shows a repeatable way to use AI for test design **without losing quality**:

1. **Standards**: templates for scenarios (Gherkin) and test cases, based on classic test design techniques
2. **Prompts**: the prompts used to generate scenarios, saved so anyone can repeat them
3. **Human review**: a checklist and a log of what the AI got wrong, missed or invented, and how it was fixed
4. **Real application**: a test plan, reviewed scenarios, real execution with screenshots, and bug reports for Automation Exercise

## Standards

| Standard | What it defines |
| --- | --- |
| [Scenario standard](standards/scenario-template.md) | Gherkin template, 7 writing rules, tags, data-driven scenarios |
| [Test case standard](standards/test-case-template.md) | Test case fields, priority guide, status rules |
| [Test design techniques](standards/test-design-techniques.md) | Equivalence partitioning, boundary values, decision tables, state transitions, error guessing |
| [AI review checklist](standards/ai-review-checklist.md) | How every AI-generated scenario is checked before use, and how changes are logged |

## Prompts

| Prompt | Use it for |
| --- | --- |
| [Generate scenarios from a user story](prompts/generate-scenarios.md) | The first draft: covers every acceptance criterion and lists assumptions and open questions instead of guessing |
| [Apply one test design technique](prompts/apply-technique.md) | Going deeper on one field or rule with a named technique |

## Ground rules

- **No invented results.** Every test case marked as executed was run on the real site, with evidence.
- **The company context is simulated.** The user stories are written as if a product team had asked for the tests. The site itself is real.
- **Before and after.** The raw AI output is kept unchanged, next to the reviewed version.

## Project structure

```
ai-assisted-test-design/
├── standards/               Scenario and test case templates, techniques, review checklist
├── prompts/                 Prompts used to generate scenarios
└── automation-exercise/
    ├── exploration-notes.md What was seen on the real site: fields, messages, candidate bugs
    ├── user-stories.md      Simulated context: user stories with acceptance criteria
    ├── test-plan.md         Scope, risks, what is out of scope
    ├── ai-output/           Scenarios exactly as the AI generated them
    ├── scenarios/           Reviewed scenarios (.feature)
    ├── ai-review-log.md     What the AI got wrong and what was fixed
    ├── execution.md         Result of each test case, with browser and date
    ├── bug-reports/         Bugs found, with screenshots
    └── test-summary.md      Final report
```

## Related projects

- [playwright-saucedemo](https://github.com/Jeniffersouza/playwright-saucedemo): end-to-end UI tests with Playwright
- [api-tests-restful-booker](https://github.com/Jeniffersouza/api-tests-restful-booker): API tests with Playwright

## License

[MIT](LICENSE)
