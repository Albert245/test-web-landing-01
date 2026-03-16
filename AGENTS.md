# AGENTS.md
# Repository Agent System Overview

This repository uses a **structured multi-agent development system**.

Multiple agents collaborate with clearly defined roles to ensure:

- structured planning
- controlled implementation
- architecture consistency
- maintainable code evolution

The main agents in this system are:

- Claude (Planner / Architect / Reviewer)
- Codex (Implementation Agent)

---

# Agent Roles

## Claude

Claude acts as the **planning and governance agent**.

Primary responsibilities:

- requirement clarification
- architecture design
- task planning
- scope definition
- acceptance criteria definition
- implementation review
- final approval

Claude defines **what should be built and how it should be structured**.

Detailed rules for Claude are defined in:


CLAUDE.md


---

## Codex

Codex acts as the **implementation agent**.

Primary responsibilities:

- implement planned tasks
- follow scope boundaries
- respect architecture rules
- update tests and documentation
- produce implementation reports

Codex implements **how the system is built**, based on Claude's plans.

Detailed rules for Codex are defined in:


CODEX.md


---

# Task Management System

All development work is organized into **structured tasks**.

Tasks are stored under:


TASKS/


Each task has its own folder.

Example:


TASKS/task-0001/


Each task folder may contain:


task.md
implementation_report.md
review_report.md
test_report.md


---

# Task Lifecycle

The standard task lifecycle is:


draft
planned
in_progress
review
testing
completed


Alternative states:


blocked
rejected


Role responsibilities:

| Stage | Responsible Agent |
|------|-------------------|
draft / planned | Claude |
in_progress | Codex |
review | Claude |
testing | testing agent (if present) |
completed | Claude |

---

# Task Template

New tasks must be created using the repository template:


TASK_TEMPLATE.md


Claude is responsible for creating new tasks.

Codex must not create new task folders unless explicitly instructed.

---

# Architecture Governance

System architecture rules are defined in:


ARCHITECTURE.md


This file defines:

- system structure
- module boundaries
- dependency rules
- interface expectations

Both Claude and Codex must follow these rules.

If the repository does not contain `ARCHITECTURE.md`, Claude must create it before implementation begins.

---

# Coding Standards

Repository coding and engineering standards are defined in:


STANDARDS.md


These include:

- naming conventions
- documentation rules
- testing expectations
- error handling practices
- repository structure rules

Codex must follow these standards during implementation.

---

# Agent Skill System

Agents may use reusable reasoning or execution skills.

Skill locations:


agents/skills/claude/
agents/skills/codex/


Examples of Claude skills:

- architecture analysis
- task decomposition
- scope validation
- edge case generation

Examples of Codex skills:

- implementation strategy
- contract verification
- code change validation
- test update flow

Agents should prefer using defined skills rather than inventing new workflows.

---

# Repository Governance Files

The repository uses the following governance files:


AGENTS.md
CLAUDE.md
CODEX.md
ARCHITECTURE.md
STANDARDS.md
TASK_TEMPLATE.md


Purpose of each file:

| File | Purpose |
|-----|--------|
AGENTS.md | overall agent system overview |
CLAUDE.md | rules for planning agent |
CODEX.md | rules for implementation agent |
ARCHITECTURE.md | system architecture definition |
STANDARDS.md | coding standards |
TASK_TEMPLATE.md | task specification template |

---

# Expected Collaboration Model

Development follows this sequence:


Human Request
↓
Claude
↓
Task Creation
↓
Codex Implementation
↓
Claude Review
↓
Task Completion


Architecture must always be defined **before large-scale implementation begins**.

---

# Agent Behavior Expectations

All agents working in this repository should:

- respect defined roles
- follow task lifecycle rules
- avoid modifying unrelated modules
- maintain architecture consistency
- prefer small, reviewable changes
- provide structured outputs

The goal is to maintain a **predictable, maintainable AI-assisted development workflow**.