# Prompt 1: generate scenarios from a user story

**Use it for:** the first draft of scenarios for one user story.
**Input:** one user story with its acceptance criteria, plus notes from exploring the page.
**Output:** a `.feature` file and a list of assumptions and open questions.

The output is saved unchanged in `ai-output/`, then reviewed with the [AI review checklist](../standards/ai-review-checklist.md).

## Prompt

Copy everything inside the block and replace the parts in `<...>`.

```text
You are a senior QA engineer. Write test scenarios in Gherkin for the user story below.

## User story
<paste the user story and its acceptance criteria>

## What I saw on the page
<paste notes from exploring the page: fields, buttons, exact messages>

## Rules
1. One behaviour per scenario, with exactly one When.
2. Declarative steps: describe what the user does, never clicks, ids or CSS.
3. Every Then must be observable: a message, a page, a value on screen.
4. Use concrete test data, for example "jane.doe@example.com", never "valid data".
5. Scenarios must be independent of each other.
6. The scenario title states the expected result, after an ID: <AREA>-01, <AREA>-02...
7. Cover every acceptance criterion. Include negative cases and boundary cases, not only the happy path.
8. Use Scenario Outline with Examples when the same behaviour is checked with different data.
9. Add tags: one priority (@p1 critical, @p2 important, @p3 minor), one type (@positive, @negative, @boundary), and the story id (for example @US-01).

## Do not invent
- Use only rules that appear in the user story or in my notes.
- If you need a rule or a message that is not given, do not guess it. Add it to "Open questions".
- If you make any assumption, list it under "Assumptions".

## Output format
1. The complete .feature file, in one code block.
2. "Coverage": a table that maps each acceptance criterion to the scenario IDs that cover it.
3. "Assumptions": a numbered list (write "None" if there are none).
4. "Open questions": a numbered list of what should be confirmed on the site or with the product team.
```

## Why the prompt is written this way

| Part | Reason |
| --- | --- |
| "Senior QA engineer" | Sets the level of detail and the vocabulary |
| Notes from the page | The AI cannot see the site. Without notes, it guesses fields and messages |
| The 9 rules | The same rules as the [scenario standard](../standards/scenario-template.md), so the output is easy to review |
| "Do not invent" | The most common AI mistake in test design is a rule that does not exist. Asking for assumptions makes them visible instead of hidden |
| Coverage table | Shows at a glance whether an acceptance criterion was forgotten |
