# Task Decomposer

## Purpose
Break a requested change into small, implementable, reviewable tasks.

## When to Use
Use this skill when:
- a task is larger than a single small code change
- implementation should be delegated to Codex
- multiple modules are involved
- order of execution matters

## Inputs
- task description
- architecture notes
- affected files/modules
- constraints
- acceptance goals

## Process
1. Identify the smallest meaningful implementation units.
2. Group related work without creating oversized tasks.
3. Order tasks by dependency.
4. Map each task to files/modules.
5. Attach acceptance criteria to each task.
6. Mark risky or ambiguous tasks.

## Output Format
### Task Breakdown
For each task include:
- Task ID
- Title
- Goal
- Affected files/modules
- Dependency order
- Acceptance criteria
- Risk notes

## Guardrails
- Do not create vague tasks like "fix UI" or "improve backend".
- Do not mix architecture definition with implementation steps.
- Do not produce tasks that are too large for one implementation cycle.