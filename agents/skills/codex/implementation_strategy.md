# Skill: Implementation Strategy

## Purpose
Provide a structured approach for implementing a planned task while minimizing
risk, scope creep, and architectural violations.

This skill ensures Codex implements changes in a safe and incremental way.

---

## When to Use

Use this skill when:

- beginning implementation of a task
- the change affects multiple files
- the task introduces new modules or interfaces
- the task modifies existing behavior

---

## Inputs

- task summary
- implementation plan from Claude
- scope definition
- allowed files
- architecture notes
- relevant source files

---

## Process

1. Identify the minimal set of files that must change.
2. Understand the existing behavior before modifying it.
3. Implement changes in the smallest safe increments.
4. Keep responsibilities inside the correct module.
5. Avoid unnecessary refactoring.
6. Ensure the result remains readable and reviewable.

---

## Output

Codex should proceed with implementation and internally track:

- affected modules
- change sequence
- dependency impact

---

## Guardrails

Do NOT:

- redesign architecture
- refactor unrelated modules
- introduce new dependencies without justification
- expand scope beyond allowed files