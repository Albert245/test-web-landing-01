# Edge Case Generator

## Purpose
Identify obvious and high-risk edge cases for planning, testing, and review.

## When to Use
Use this skill when:
- defining acceptance criteria
- reviewing robustness
- creating test expectations
- handling async flows, stateful UI, network, file, or input logic

## Inputs
- task description
- affected module behavior
- expected inputs/outputs
- known failure modes if any

## Process
1. Identify normal flow.
2. Identify invalid inputs, empty states, and boundary values.
3. Identify timing, retry, timeout, and duplicate-action scenarios.
4. Identify state transition risks.
5. Prioritize edge cases by impact and likelihood.

## Output Format
### Edge Cases
- case
- why it matters
- expected behavior

### Recommended Checks
- tests or validations that should exist

## Guardrails
- Do not generate unrealistic edge cases with no connection to the task.
- Do not overwhelm small tasks with excessive low-value cases.
- Focus on practical robustness.