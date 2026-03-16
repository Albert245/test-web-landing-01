# TASK_TEMPLATE.md
# Task Specification Template

This template defines the standard structure for any implementation task in this repository.

Each task must be created as a standalone specification that can be used by:
- Claude as Planner / Architect / Reviewer
- Codex as Implementation Agent
- human reviewers as final decision makers

A task is considered valid only if it contains:
- a clear problem statement
- scope boundaries
- architecture context
- implementation expectations
- acceptance criteria
- validation expectations

This template is intentionally strict to reduce ambiguity, scope drift, and architecture violations.

---

# 1. Task Metadata

## Task ID
`task-xxxx`

## Task Folder
`TASKS/task-0001/`

## Task Folder Naming Rule
Format must be:
task-0001
using sequential zero-padded 4-digit numbering.

## Title
Short, precise title for the task.

## Status
One of:
- draft
- planned
- in_progress
- review
- testing
- blocked
- completed
- rejected

## Priority
One of:
- low
- medium
- high
- critical

## Task Type
One of:
- feature
- bugfix
- refactor
- test
- docs
- infrastructure
- research
- architecture

## Requested By
Who requested the task.

## Owner Roles
- Planner: Claude
- Implementer: Codex
- Reviewer: Claude

## Created At
YYYY-MM-DD

## Updated At
YYYY-MM-DD

---

# 2. Task Summary

## Short Summary
A short explanation of the requested change.

## Problem Statement
Describe the problem or desired improvement clearly.

Focus on:
- what is wrong or missing
- why it matters
- who or what is affected

## Business / User Impact
Describe why the task is important.

Examples:
- improves UX
- fixes broken workflow
- prevents failure
- supports new feature
- reduces maintenance risk

---

# 3. Requested Outcome

## Desired Result
Describe the expected end state after implementation.

## Non-Goals
Explicitly list things that are NOT part of this task.

This section is required to prevent scope creep.

Examples:
- no visual redesign
- no architecture rewrite
- no dependency changes
- no unrelated cleanup
- no API version change

---

# 4. Requirement Clarification

## Known Facts
List confirmed facts only.

## Open Questions
List ambiguities or unanswered questions.

## Assumptions
List assumptions made for planning.

All assumptions must be explicit.
If assumptions are risky, they must be reviewed before implementation.

---

# 5. Architecture Context

## Related Modules
List the modules, folders, or systems affected.

## Current Behavior
Briefly describe how the relevant part of the system currently works.

## Intended Behavior
Describe how the system should behave after the task is implemented.

## Architecture Notes
List architectural constraints relevant to this task.

Examples:
- UI must not call transport layer directly
- service layer owns request orchestration
- no circular dependencies
- reuse existing state store
- preserve current module ownership

## Dependency Notes
Describe any relevant dependencies or integration points.

---

# 6. Scope Definition

## Allowed Files
List files or folders that may be modified.

Examples:
- `src/diagnostics/*`
- `src/ui/panel/*`
- `tests/diagnostics/*`

## Restricted Files
List files or folders that must not be modified.

Examples:
- `src/core/*`
- `src/shared/config/*`
- global routing files

## Allowed New Files
List any new files or folders that may be created if needed.

If no new files are allowed, explicitly write:
- none

## Out-of-Scope Changes
Explicitly list changes that must not happen.

Examples:
- no folder restructuring
- no global naming migration
- no unrelated refactor
- no dependency injection redesign

---

# 7. Interface / Contract Expectations

## Inputs
Describe the expected inputs relevant to this task.

Include:
- parameters
- events
- state inputs
- API requests
- configuration inputs

## Outputs
Describe the expected outputs.

Include:
- return values
- events emitted
- UI changes
- persisted data
- log entries
- API responses

## Error Handling Expectations
Describe expected failure behavior.

Examples:
- return validation error
- show empty state
- preserve previous state on failure
- timeout should emit failure event

## Side Effects
Describe expected side effects, if any.

Examples:
- writes config
- updates local store
- logs event
- triggers API request

---

# 8. Implementation Planning

## Implementation Strategy
Describe the preferred implementation direction.

This should be architecture-aware and minimal in scope.

## Step-by-Step Plan
List the implementation steps in order.

Each step should be:
- specific
- small enough to review
- directly connected to the task

## Risks
List implementation risks.

Examples:
- hidden coupling
- event ordering issues
- regression in existing flow
- stale state
- timeout handling complexity

## Fallback / Safe Alternative
If relevant, describe a simpler fallback implementation that still satisfies minimum requirements.

---

# 9. Acceptance Criteria

Each criterion must be testable.

## Functional Acceptance Criteria
Examples:
- user can open the diagnostics sidebar
- timeout state is shown after request expiration
- settings persist after app restart

## Technical Acceptance Criteria
Examples:
- no restricted files are changed
- no architecture boundary is violated
- no circular dependency is introduced
- public interfaces remain explicit

## Documentation Acceptance Criteria
Examples:
- new public functions have docstrings
- new module has header comment or module note
- changed behavior is documented where required

## Test Acceptance Criteria
Examples:
- existing tests updated where needed
- new behavior has test coverage
- regression path is verified

---

# 10. Edge Cases

List obvious and high-value edge cases.

For each edge case include:
- case
- expected behavior
- importance

Examples:
- empty input
- invalid ID
- duplicate action
- timeout
- disconnected transport
- repeated open/close sequence
- stale cached state

---

# 11. Validation Plan

## Review Checks
What Claude must verify during review.

Examples:
- scope compliance
- architecture compliance
- maintainability
- missing docs
- interface safety

## Test Checks
What must be tested.

Examples:
- happy path
- edge cases
- regression behavior
- error path

## Evidence Required
What proof is required before approval.

Examples:
- changed file list
- implementation report
- test report
- screenshots
- logs
- traces
- videos

---

# 12. Implementation Handoff to Codex

## Codex Instructions
Concrete instructions for Codex.

This section should include:
- what to implement
- what not to change
- what to preserve
- any code style or structure constraints

## Codex Completion Requirements
Codex must provide:
- summary
- files changed
- new files
- scope notes
- architecture notes
- tests updated/added
- documentation updates
- assumptions
- remaining risks

Codex must not claim completion without providing this report.

---

# 13. Review Handoff to Claude

## Review Focus
List the most important things Claude must review.

Examples:
- architecture boundary compliance
- hidden side effects
- state transition correctness
- edge case handling
- documentation completeness

## Approval Conditions
Claude may approve only if:
- acceptance criteria are satisfied
- implementation remains in scope
- architecture is respected
- required docs are present
- required tests are present
- no blocking risk remains unresolved

---

# 14. Final Decision

## Review Verdict
One of:
- approved
- approved_with_changes
- requires_revision
- blocked
- rejected

## Reviewer Notes
Short structured summary of the decision.

---

# 15. Task Artifact Links

Reference related files when available.

Examples:
- implementation report: `TASKS/task-xxxx/implementation_report.md`
- review report: `TASKS/task-xxxx/review_report.md`
- test report: `TASKS/task-xxxx/test_report.md`
- screenshots: `TASKS/task-xxxx/artifacts/screenshots/`
- logs: `TASKS/task-xxxx/artifacts/logs/`

---

# 16. Completion Definition

A task is complete only when all of the following are true:

1. The requested outcome is implemented
2. The change remains within approved scope
3. Architecture constraints are respected
4. Acceptance criteria are satisfied
5. Required documentation is updated
6. Required tests are added or updated
7. Implementation and review artifacts exist
8. Claude has issued an approval verdict

If any of the above is missing, the task is not complete.