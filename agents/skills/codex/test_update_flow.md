# Skill: Test Update Flow

## Purpose

Ensure tests remain aligned with the behavior implemented by Codex.

---

## When to Use

Use this skill when:

- functionality changes
- new features are added
- behavior changes affect existing tests
- regression risk exists

---

## Inputs

- acceptance criteria
- changed files
- existing tests
- expected behavior

---

## Process

1. Identify tests affected by the change.
2. Update tests if behavior changed.
3. Add tests if new behavior was introduced.
4. Confirm tests still represent acceptance criteria.
5. Avoid unnecessary test duplication.

---

## Output

### Test Changes

- updated tests
- new tests added
- unchanged tests verified

### Coverage Notes

- important scenarios covered
- missing test areas if any

---

## Guardrails

Do NOT:

- remove failing tests without explanation
- change tests to hide incorrect behavior
- create excessive tests unrelated to the change