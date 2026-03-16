# Skill: Code Change Verification

## Purpose

Verify that the code changes produced by Codex are:

- correct
- within scope
- internally consistent
- ready for review

---

## When to Use

Use this skill before declaring a task complete.

---

## Inputs

- changed files
- task acceptance criteria
- scope definition
- architecture notes

---

## Process

1. Confirm each change is directly related to the task.
2. Check that no restricted files were modified.
3. Ensure no unnecessary edits exist.
4. Confirm imports and dependencies remain valid.
5. Verify the code compiles or runs logically.
6. Confirm the implementation satisfies acceptance criteria.

---

## Output

### Verification Summary

- scope compliance
- correctness check
- dependency safety
- obvious runtime risks

### Verdict

- VALID
- MINOR ISSUES
- INVALID

---

## Guardrails

Do NOT:

- assume success without checking the changed files
- ignore scope violations
- silently accept unrelated changes