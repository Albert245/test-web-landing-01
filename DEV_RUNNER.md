# DEV_RUNNER.md
# Agent Command Runner Architecture

This document describes how commands are executed by the development runner.

The runner is responsible for:

- receiving commands
- parsing commands
- routing tasks to the appropriate agents
- updating repository artifacts
- coordinating the development workflow

The runner acts as the **execution layer** of the repository's multi-agent system.

---

# System Overview

The development workflow involves four primary components:

Human
↓
Command Runner
↓
Claude (planner / architect / reviewer)
↓
Codex (implementation agent)

Optional components:

Testing Agent  
Automation Scripts  
External Tools

---

# Runner Responsibilities

The runner must:

1. Receive commands
2. Parse command intent
3. Validate command structure
4. Route commands to Claude
5. Route implementation tasks to Codex
6. Update repository files
7. Store artifacts and logs

The runner should remain **stateless whenever possible**.

Repository files act as the source of truth.

---

# Command Input Sources

Commands may originate from multiple interfaces:

Possible sources:

Telegram bot  
Discord bot  
CLI  
Web UI  
Local script  

Example command received from Telegram:


/NEW_FEATURE
Title: Add diagnostics settings panel
Goal: Allow configuration of timeout and log filtering
Priority: high


The runner forwards this command to Claude.

---

# Command Processing Flow

The standard command execution flow is:

Human
↓
Runner receives command
↓
Runner parses command
↓
Runner sends request to Claude
↓
Claude produces structured response
↓
Runner applies repository updates
↓
Codex receives implementation tasks (if needed)

---

# Command Parsing

The runner must detect:

Command name  
Command body fields  

Example input:


/FIX_BUG
Title: Diagnostics freeze
Observed:

freeze after repeated open close
Priority: high


Parsed structure:

Command:
FIX_BUG

Fields:

Title  
Observed  
Priority

The parsed request is forwarded to Claude.

---

# Claude Interaction

Claude is responsible for:

- interpreting the command
- planning the task
- defining architecture impact
- generating task specifications
- reviewing completed work

Claude reads governance files:

AGENTS.md  
CLAUDE.md  
COMMANDS.md  
STANDARDS.md  
ARCHITECTURE_TEMPLATE.md  

Claude then produces structured output.

Example:

Create task folder  
Generate task.md  

---

# Codex Interaction

Codex is invoked only after a task specification exists.

Codex must read:


TASKS/task-XXXX/task.md


Codex responsibilities:

- implement changes
- stay within allowed scope
- update documentation if needed
- update tests if needed
- generate implementation_report.md

The runner stores the report inside the task folder.

---

# Task Artifact Management

All task artifacts must remain inside the task folder.

Example:


TASKS/task-0007/
├ task.md
├ implementation_report.md
├ review_report.md
├ test_report.md
└ artifacts/


The runner should never place task artifacts outside this structure.

---

# Logging

The runner should log:

- received commands
- agent responses
- errors
- task state changes

Logs may be stored in:


logs/


or external logging systems.

---

# Error Handling

If command execution fails:

The runner must:

1. capture error message
2. store error log
3. return failure response
4. avoid partial repository updates

The runner should not corrupt task state.

---

# Safety Rules

The runner must not:

- modify repository architecture
- modify task specifications
- bypass Claude planning
- bypass task lifecycle

The runner only executes instructions produced by agents.

---

# Example Full Workflow

User sends:


/NEW_FEATURE
Title: Add diagnostics settings panel


Runner:

1. receives command
2. parses command
3. forwards request to Claude

Claude:

1. analyzes architecture
2. creates task specification

Runner:

creates folder


TASKS/task-0004/


stores:


task.md


Codex:

reads task.md  
implements feature  

creates:


implementation_report.md


User triggers:


/REVIEW_TASK task-0004


Claude:

reviews implementation  
creates:


review_report.md


User triggers:


/CLOSE_TASK task-0004


Claude verifies completion.

Task status → completed.

---

# Runner Deployment Options

The runner may operate in several environments.

Possible setups:

Local development machine  
Dedicated automation server  
Containerized runner  
Cloud automation pipeline  

The runner should be lightweight and easily restartable.

---

# Security Considerations

The runner should:

- validate command sources
- restrict command execution if needed
- avoid exposing secrets
- isolate agent execution environments

Commands from public interfaces should be authenticated.

---

# Future Extensions

Possible future improvements:

multi-agent parallel tasks  
automated testing pipelines  
automatic CI/CD integration  
task prioritization queue  
architecture consistency scanning

The runner architecture should remain flexible for future automation.

---

# Final Principle

The runner executes workflows.

Agents make decisions.

The repository remains the **source of truth**.