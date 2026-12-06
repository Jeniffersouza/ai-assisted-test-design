# Prompt 2: apply one test design technique

**Use it for:** going deeper on one field or rule, after the first draft from [Prompt 1](generate-scenarios.md).
**Input:** the field or rule, its known limits, and the technique to apply.
**Output:** a table of test values with the reason for each, then the scenarios.

A general prompt tends to produce happy paths. Naming one technique forces the AI to be systematic. The techniques are described in [test-design-techniques.md](../standards/test-design-techniques.md).

## Prompt

```text
You are a senior QA engineer. Apply the technique "<technique>" to the item below.
Techniques you may be asked for: equivalence partitioning, boundary value analysis,
decision table, state transition.

## Item to test
<the field, rule or feature, for example: "Quantity field on the product page">

## Known rules
<what is confirmed: limits, formats, conditions. Write "unknown" for anything not confirmed>

## Steps
1. Explain in 2 or 3 lines how the technique applies to this item.
2. Build the table for the technique:
   - Equivalence partitioning: group | example value | expected result
   - Boundary value analysis: value | why this value | expected result
   - Decision table: one column per combination of conditions, last row = expected result
   - State transition: list of states, valid transitions, at least one invalid transition
3. Turn each row or column into a Gherkin scenario, following these rules:
   one When per scenario, declarative steps, observable Then, concrete data,
   an ID in the title, tags for priority (@p1/@p2/@p3), type (@positive/@negative/@boundary) and story id.
   Use Scenario Outline when only the data changes.

## Do not invent
- If a limit or rule is "unknown", do not choose a value for it. Write the question instead
  (for example, "What is the maximum quantity?") and skip the cases that depend on it.

## Output format
1. Explanation
2. Technique table
3. The .feature file, in one code block
4. Open questions
```

## Example of a filled-in input

Illustrative only: the real rules are filled in after exploring the site.

```text
## Item to test
Quantity field on the product details page

## Known rules
Minimum: 1
Maximum: unknown
Non-numeric input: unknown
```

With "Maximum: unknown", a good answer asks for the maximum instead of inventing one. That behaviour is checked during the review.
