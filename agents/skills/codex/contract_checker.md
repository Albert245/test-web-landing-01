# Skill: Contract Checker

## Purpose

Ensure that functions, modules, and interfaces introduced or modified by Codex
respect expected input/output contracts.

---

## When to Use

Use this skill when:

- new functions are introduced
- APIs are modified
- module interfaces change
- data structures change

---

## Inputs

- changed code
- expected interface definitions
- architecture notes
- task acceptance criteria

---

## Process

1. Identify new or modified public interfaces.
2. Verify input parameters are clearly defined.
3. Verify return values match expected usage.
4. Ensure error conditions are handled or documented.
5. Confirm that side effects are explicit.

---

## Output

### Contract Review

- input clarity
- output clarity
- error handling
- side effects

### Contract Verdict

- SAFE
- NEEDS CLARIFICATION
- BROKEN

---

## Guardrails

Do NOT:

- silently change public interfaces
- introduce hidden side effects
- leave ambiguous input/output behavior