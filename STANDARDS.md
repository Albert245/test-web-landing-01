# STANDARDS.md
# Repository Engineering Standards

This document defines the coding and engineering standards used in this repository.

All implementation agents must follow these standards when modifying or creating code.

These standards ensure:

- consistent code structure
- predictable behavior
- easier reviews
- maintainable long-term architecture

---

# General Principles

Code written in this repository should follow these principles:

1. **Clarity over cleverness**
2. **Consistency over personal style**
3. **Small, focused changes**
4. **Explicit behavior over implicit behavior**
5. **Readable code over compact code**

Code should be easy for other developers and agents to understand.

---

# Naming Conventions

Names should be descriptive and consistent.

## Variables

Use clear, descriptive names.

Examples:

good:

user_id
request_timeout
task_status

bad:

x
tmp
data1


---

## Functions

Functions should use clear verbs.

Examples:


create_task()
validate_scope()
load_user_data()
generate_report()


Avoid vague names:


doStuff()
handle()
processData()


---

## Classes / Modules

Names should represent responsibility.

Examples:


TaskManager
ScopeValidator
ArchitectureAnalyzer


Avoid overly generic names.

---

# Function Design

Functions should be small and focused.

Rules:

- one responsibility per function
- avoid deeply nested logic
- avoid long functions
- prefer readable control flow

Recommended structure:


validate input
perform main logic
return result


Functions should avoid hidden side effects.

---

# File Organization

Files should have clear purpose.

Recommended structure:


imports
constants
public functions
internal helpers


Avoid mixing unrelated logic in the same file.

If a file becomes too large, split it into modules.

---

# Documentation Rules

Public functions and modules must include documentation.

Documentation should explain:

- purpose
- inputs
- outputs
- side effects (if any)

Example:


Creates a new task entry.

Parameters:

task_name: name of the task

Returns:

task_id


Comments should explain **intent**, not obvious code.

Avoid comments that repeat code behavior.

---

# Error Handling

Error handling must be explicit.

Avoid:

- silent failures
- ignored exceptions
- hidden fallback behavior

Prefer:

- explicit error messages
- predictable failure modes
- clear return states

Example:


if task_id is None:
raise TaskCreationError("task_id cannot be None")


---

# Logging

When logging is required:

- logs should describe meaningful events
- logs should help debugging
- avoid excessive log noise

Example events to log:

- task creation
- API failures
- unexpected errors

---

# Testing Standards

When modifying functionality, tests should be updated accordingly.

Tests should cover:

- expected behavior
- important edge cases
- regression risks

Prefer small, focused tests.

Avoid tests that depend on external state.

---

# Code Change Scope

Code changes must remain within task scope.

Agents must not:

- modify unrelated modules
- refactor unrelated files
- introduce large changes without planning

If larger changes are required, the task scope must be updated.

---

# Dependency Management

Dependencies should be introduced carefully.

Rules:

- avoid unnecessary libraries
- prefer standard libraries when possible
- justify large dependencies

New dependencies should be documented.

---

# Refactoring Rules

Refactoring is allowed only when:

- required by the task
- approved in task scope
- safe and limited in impact

Large refactors should be planned as separate tasks.

---

# Review Readiness

Code must be left in a state that is easy to review.

Before marking implementation ready:

- code compiles or runs
- tests are updated
- documentation is present
- implementation report is created

---

# Consistency Rule

When modifying existing code:

Agents must follow the style already used in the file unless the task explicitly requests refactoring.

Consistency inside a module is more important than strict rule enforcement.

---

# Final Principle

The goal of these standards is not strict formatting.

The goal is to ensure:

- predictable development
- maintainable architecture
- clear collaboration between agents.