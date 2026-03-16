# COMMANDS.md
# Repository Command Workflow

This file defines the command-based workflow used by the repository agent system.

Commands are the primary entry points for structured collaboration between:

- Human
- Claude
- Codex
- Testing agents

Commands are used to:

- initialize projects
- create tasks
- define features
- fix bugs
- refactor safely
- review work
- validate work
- close tasks

Commands should be treated as **workflow intents**, not casual chat messages.

---

# Command Design Principles

All commands must follow these principles:

1. One command = one primary intent
2. Commands must map to a clear lifecycle step
3. Commands must create or update structured task artifacts
4. Commands must respect role boundaries
5. Commands must not bypass planning, scope, or review

Claude is responsible for interpreting commands and routing them into the repository workflow.

---

# Command Syntax

Commands begin with a leading slash.

Example:

```text
/NEW_FEATURE
``` id="yhpss1"

Commands may include structured fields below them.

Preferred human-readable format:

```text
/NEW_FEATURE
Title: Add settings sidebar
Goal: Allow users to configure diagnostics timeout and log options
Constraints:
- reuse current persistence layer
- no layout redesign
Priority: high
``` id="ihg08f"

The command name identifies intent.  
The body provides task details.

---

# Command List

Supported core commands:

```text
/INIT_PROJECT
/NEW_TASK
/NEW_FEATURE
/FIX_BUG
/REFACTOR
/REVIEW_TASK
/TEST_TASK
/CLOSE_TASK
``` id="6nnjmf"

---

# Command Routing

## Claude handles:

- /INIT_PROJECT
- /NEW_TASK
- /NEW_FEATURE
- /FIX_BUG
- /REFACTOR
- /REVIEW_TASK
- /CLOSE_TASK

## Codex handles:

- implementation after Claude creates a task
- implementation only inside a defined task folder

## Testing agents handle:

- /TEST_TASK
- test evidence generation
- test artifact creation

---

# Project Initialization

## /INIT_PROJECT

### Purpose
Initialize a new project before implementation begins.

### When to Use
Use when:
- the project is new
- architecture is not yet defined
- the repository does not yet contain a valid `ARCHITECTURE.md`

### Input Example

```text
/INIT_PROJECT
Project Name: MakerLab Landing
Project Type: web app
Primary Goals:
- scalable structure
- reusable UI foundation
- maintainable architecture
Constraints:
- AI-agent friendly
- future expansion expected
``` id="twgzbk"

### Claude Responsibilities
Claude must:

1. analyze the project request
2. generate `ARCHITECTURE.md` using `ARCHITECTURE_TEMPLATE.md`
3. propose an initial stack if needed
4. define initial module structure
5. create the first task if implementation should begin

### Expected Outputs
Possible outputs:

```text
ARCHITECTURE.md
TASKS/task-0001/task.md
``` id="f5n1jy"

### Notes
Implementation must not begin before project architecture is defined.

---

# Generic Task Creation

## /NEW_TASK

### Purpose
Create a generic structured task when the work does not clearly fall into feature, bugfix, or refactor categories.

### Input Example

```text
/NEW_TASK
Title: Improve diagnostics session flow
Goal: clean up timeout handling and response state transitions
Priority: high
``` id="gcfdd8"

### Claude Responsibilities
Claude must:

1. clarify the request if needed
2. analyze architecture impact
3. create the next task folder
4. create `task.md` using `TASK_TEMPLATE.md`
5. set task status to `planned`

### Expected Outputs

```text
TASKS/task-000X/task.md
``` id="5ehrcv"

Where `task-000X` is the next sequential task folder.

---

# Feature Workflow

## /NEW_FEATURE

### Purpose
Create a new feature task.

### When to Use
Use when the request introduces new functionality.

### Input Example

```text
/NEW_FEATURE
Title: Add settings sidebar
Goal: Allow users to configure diagnostics timeout and log display options
Constraints:
- reuse existing settings persistence layer if possible
- no redesign of current layout
Priority: high
``` id="a0ld32"

### Claude Responsibilities
Claude must:

1. analyze relevant architecture
2. define affected modules
3. define allowed and restricted files
4. define acceptance criteria
5. define edge cases
6. create a task folder and `task.md`
7. hand off implementation to Codex

### Expected Outputs

```text
TASKS/task-000X/task.md
``` id="npce2n"

---

# Bugfix Workflow

## /FIX_BUG

### Purpose
Create a structured bugfix task.

### When to Use
Use when behavior is broken, unstable, incorrect, or inconsistent.

### Input Example

```text
/FIX_BUG
Title: Diagnostics tab freezes after repeated open/close
Observed:
- freeze after 5 to 6 cycles
- duplicate log rendering
Evidence:
- attached video
- attached log
Priority: high
``` id="j58ldv"

### Claude Responsibilities
Claude must:

1. convert raw bug feedback into a structured problem statement
2. define expected vs actual behavior
3. define reproduction steps
4. identify likely affected modules
5. define validation expectations
6. create `task.md`

### Expected Outputs

```text
TASKS/task-000X/task.md
``` id="l4ub0q"

---

# Refactor Workflow

## /REFACTOR

### Purpose
Create a controlled refactor task.

### When to Use
Use when the goal is structural improvement rather than new behavior.

### Input Example

```text
/REFACTOR
Target: src/diagnostics/session_manager.py
Reason:
- too many responsibilities
- hard to test
Constraints:
- no public API break
- no behavior change
Priority: medium
``` id="c90r01"

### Claude Responsibilities
Claude must:

1. assess refactor safety
2. define architecture-sensitive boundaries
3. define non-goals clearly
4. define regression expectations
5. create task specification

### Expected Outputs

```text
TASKS/task-000X/task.md
``` id="sqp1mp"

---

# Review Workflow

## /REVIEW_TASK

### Purpose
Review a task that has already been implemented.

### Input Example

```text
/REVIEW_TASK task-0007
``` id="ehesij"

### Preconditions
The following file must exist:

```text
TASKS/task-0007/task.md
TASKS/task-0007/implementation_report.md
``` id="dkoj1r"

### Claude Responsibilities
Claude must:

1. read `task.md`
2. read `implementation_report.md`
3. evaluate:
   - scope compliance
   - architecture compliance
   - acceptance criteria
   - documentation completeness
   - edge case handling
4. produce `review_report.md`

### Expected Output

```text
TASKS/task-0007/review_report.md
``` id="c8cxff"

### Allowed Verdicts

```text
APPROVED
APPROVED_WITH_CHANGES
REQUIRES_REVISION
BLOCKED
REJECTED
``` id="6u4ixw"

---

# Testing Workflow

## /TEST_TASK

### Purpose
Run or define validation for an existing task.

### Input Example

```text
/TEST_TASK task-0007
Mode: regression
``` id="5chete"

### Supported Modes

```text
smoke
functional
regression
edge
manual_assist
``` id="vc5rjf"

### Responsibilities
The testing agent must:

1. read `task.md`
2. map acceptance criteria to test checks
3. run or define required validation
4. collect evidence
5. create `test_report.md`

### Expected Outputs

```text
TASKS/task-0007/test_report.md
TASKS/task-0007/artifacts/
``` id="9n04ou"

Artifacts may include:

- screenshots
- logs
- traces
- videos

---

# Task Closure Workflow

## /CLOSE_TASK

### Purpose
Close a task after implementation, review, and required testing are complete.

### Input Example

```text
/CLOSE_TASK task-0007
``` id="uw0by9"

### Preconditions
Claude must verify that required artifacts exist.

At minimum:

```text
TASKS/task-0007/task.md
TASKS/task-0007/implementation_report.md
TASKS/task-0007/review_report.md
``` id="nczkkd"

When testing is required:

```text
TASKS/task-0007/test_report.md
``` id="h5pcz0"

### Claude Responsibilities
Claude must verify:

- requested behavior is implemented
- scope has been respected
- architecture has been respected
- required documentation exists
- required testing exists
- final review has passed

If all requirements are met, Claude may set task status to:

```text
completed
``` id="6nhf01"

---

# Task Numbering Rules

Claude is responsible for assigning task IDs.

Task folders must use this format:

```text
task-0001
task-0002
task-0003
``` id="g8vzw4"

Rules:

- 4-digit zero-padded numbering
- sequential numbering only
- no renaming of existing task folders
- no gaps introduced intentionally

`task-000X` is used in documentation only as a placeholder.

---

# Command Constraints

Commands must not:

- bypass architecture definition
- bypass task creation
- trigger implementation without `task.md`
- close tasks without review
- merge multiple unrelated intents into one command

Examples of bad usage:

```text
/FIX_BUG and also refactor settings and add new feature
``` id="bc323q"

Each command should trigger one coherent workflow.

---

# Recommended Minimal Workflow

For most projects, the minimum recommended command flow is:

```text
/INIT_PROJECT
/NEW_FEATURE
/REVIEW_TASK task-000X
/TEST_TASK task-000X
/CLOSE_TASK task-000X
``` id="v0koum"

For bug-driven work:

```text
/FIX_BUG
/REVIEW_TASK task-000X
/TEST_TASK task-000X
/CLOSE_TASK task-000X
``` id="0hgk2j"

---

# Command Interpretation Notes

Claude should interpret commands conservatively.

If a command is ambiguous, Claude should:

1. clarify the request
2. avoid guessing hidden requirements
3. create the smallest valid task specification

Command handling must remain consistent with:

```text
AGENTS.md
CLAUDE.md
CODEX.md
TASK_TEMPLATE.md
ARCHITECTURE_TEMPLATE.md
STANDARDS.md
``` id="4n5ot4"

---

# Final Principle

Commands are not shortcuts around engineering discipline.

Commands are structured triggers for the repository workflow.

They must always preserve:

- planning
- architecture
- scope control
- reviewability
- maintainability