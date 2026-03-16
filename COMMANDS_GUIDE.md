# COMMANDS_GUIDE.md
# Command Usage Guide

This document explains how to use the command system defined in:

COMMANDS.md

Commands are used to trigger structured workflows inside the repository's
multi-agent development system.

The main agents are:

- Claude (planner / architect / reviewer)
- Codex (implementation agent)
- testing agents (optional)

Commands should be used instead of informal instructions.

---

# Command Structure

Commands always start with a slash.

Example:

/NEW_FEATURE

Commands may include structured fields.

Example:

/NEW_FEATURE
Title: Add settings sidebar
Goal: Allow users to configure diagnostics settings
Constraints:
- reuse existing persistence layer
- avoid layout redesign
Priority: high

Claude interprets the command and creates a structured task.

---

# Command Overview

The core commands are:

/INIT_PROJECT
/NEW_TASK
/NEW_FEATURE
/FIX_BUG
/REFACTOR
/REVIEW_TASK
/TEST_TASK
/CLOSE_TASK

Each command maps to a specific step in the development lifecycle.

---

# Typical Workflow

A typical feature workflow looks like this:

Human
↓
/NEW_FEATURE
↓
Claude creates task specification
↓
Codex implements
↓
/REVIEW_TASK
↓
/TEST_TASK
↓
/CLOSE_TASK

---

# Project Initialization

## /INIT_PROJECT

Use when starting a new project.

Example:

/INIT_PROJECT
Project Name: MakerLab Landing
Project Type: web app
Primary Goals:
- scalable architecture
- reusable UI components
- maintainable structure
Constraints:
- agent-friendly repository
- long-term extensibility

Expected Claude actions:

- generate ARCHITECTURE.md
- propose module structure
- create initial task if needed

Example output:

ARCHITECTURE.md
TASKS/task-0001/task.md

---

# Creating a General Task

## /NEW_TASK

Use when the request does not clearly fall into feature, bugfix, or refactor.

Example:

/NEW_TASK
Title: Improve diagnostics session flow
Goal: Clean up timeout handling and response state transitions
Priority: high

Claude will:

- clarify scope if necessary
- create task folder
- generate task.md

Result:

TASKS/task-000X/task.md

---

# Creating a Feature

## /NEW_FEATURE

Use when adding new functionality.

Example:

/NEW_FEATURE
Title: Add settings sidebar
Goal: Allow users to configure diagnostics timeout and log options
Constraints:
- reuse existing settings persistence layer
- no major layout redesign
Priority: high

Claude will:

1. analyze architecture impact
2. define affected modules
3. define allowed files
4. define acceptance criteria
5. create task specification

Output:

TASKS/task-000X/task.md

Codex will later implement the feature.

---

# Fixing a Bug

## /FIX_BUG

Use when something is broken or behaving incorrectly.

Example:

/FIX_BUG
Title: Diagnostics tab freezes after repeated open/close
Observed:
- freeze after 5 cycles
- duplicate log rendering
Evidence:
- application log attached
Priority: high

Claude will:

- create structured bug report
- define reproduction steps
- define expected behavior
- create bugfix task

Output:

TASKS/task-000X/task.md

---

# Refactoring Code

## /REFACTOR

Use when improving structure without changing behavior.

Example:

/REFACTOR
Target: src/diagnostics/session_manager.py
Reason:
- too many responsibilities
- difficult to test
Constraints:
- no behavior change
- no public API break
Priority: medium

Claude will:

- analyze architecture risks
- define refactor boundaries
- create controlled refactor task

Output:

TASKS/task-000X/task.md

---

# Reviewing Work

## /REVIEW_TASK

Used after Codex finishes implementation.

Example:

/REVIEW_TASK task-0007

Claude will:

- read task.md
- read implementation_report.md
- evaluate architecture compliance
- verify scope boundaries
- produce review_report.md

Possible verdicts:

APPROVED
APPROVED_WITH_CHANGES
REQUIRES_REVISION
BLOCKED
REJECTED

---

# Testing Work

## /TEST_TASK

Runs validation for a completed implementation.

Example:

/TEST_TASK task-0007
Mode: regression

Supported modes:

smoke
functional
regression
edge
manual_assist

Output:

TASKS/task-0007/test_report.md
TASKS/task-0007/artifacts/

Artifacts may include:

- screenshots
- logs
- traces
- videos

---

# Closing a Task

## /CLOSE_TASK

Closes a task after review and testing are complete.

Example:

/CLOSE_TASK task-0007

Claude verifies:

- task.md exists
- implementation_report.md exists
- review_report.md exists
- test_report.md exists (if required)
- acceptance criteria satisfied

If successful:

task status → completed

---

# Command Best Practices

Good commands are:

clear
focused
structured

Bad example:

/FIX_BUG and also add new feature and refactor code

Good example:

/FIX_BUG
Title: Session freeze when closing diagnostics tab

Commands should express one intent only.

---

# Minimal Command Set

For most projects, only five commands are required:

/INIT_PROJECT
/NEW_FEATURE
/FIX_BUG
/REVIEW_TASK
/CLOSE_TASK

The remaining commands support more advanced workflows.

---

# Relationship to Repository Governance

Commands must respect repository rules defined in:

AGENTS.md
CLAUDE.md
CODEX.md
STANDARDS.md
TASK_TEMPLATE.md
ARCHITECTURE_TEMPLATE.md

Commands should never bypass architecture, planning, or review processes.

---

# Final Principle

Commands are structured workflow triggers.

They help maintain:

predictable development
architecture safety
clean task lifecycle
effective collaboration between human and AI agents.