# DOCUMENTATION_STANDARDS.md
# User Documentation Writing Standards

This document defines the standards for writing **user-facing documentation**.

User documentation is written for **end users**, not developers.

The purpose of user documentation is to help users:

- understand the product
- get started quickly
- learn available features
- complete real tasks
- solve common problems

User documentation must avoid implementation details and internal engineering concepts.

---

# Documentation Audience

User documentation is written for:

- product users
- operators
- testers
- new users onboarding to the product

User documentation is **not written for developers**.

Developer documentation belongs elsewhere.

---

# Documentation Principles

All user documentation must follow these principles.

### 1. User-focused

Explain what the user can do with the product.

Do not describe how the product is implemented.

Bad example:

"The system calls an API endpoint to retrieve configuration data."

Good example:

"The application loads your saved settings automatically when it starts."

---

### 2. Task-oriented

Documentation should help users accomplish tasks.

Focus on:

- what the user wants to achieve
- how to achieve it step-by-step

Example:

Bad:

"This feature manages diagnostics sessions."

Good:

"You can start a diagnostics session to monitor device responses in real time."

---

### 3. Clear and simple language

Avoid unnecessary technical jargon.

Prefer:

- short sentences
- clear explanations
- everyday terminology

Define new terms before using them.

---

### 4. Step-by-step instructions

Whenever possible, provide clear step-by-step workflows.

Example format:

1. Open the Diagnostics tab
2. Click **Start Session**
3. Select the device you want to monitor
4. Click **Start**

The session will begin and logs will appear in the trace panel.

---

### 5. Explain visible behavior

Documentation should describe:

- what the user sees
- what the user can do
- what happens after an action

Avoid internal explanations.

---

### 6. Include examples

Examples help users understand how features work.

Examples may include:

- typical user workflows
- common use cases
- configuration examples

Example:

"You can use the filter option to display only error messages in the log view."

---

### 7. Include warnings and limitations

Users must be informed about:

- limitations
- destructive actions
- required conditions
- possible side effects

Example:

"Stopping a diagnostics session will clear the current trace buffer."

---

### 8. Troubleshooting support

Documentation should include solutions to common problems.

Example format:

Problem  
Possible Cause  
Solution

Example:

Problem: The diagnostics panel does not update.

Solution: Ensure a session is running and the device connection is active.

---

# Documentation Scope

User documentation should describe:

- product overview
- user interface elements
- user workflows
- configuration options
- expected results
- common problems
- recommended usage patterns

User documentation should NOT include:

- source code
- internal modules
- class names
- file names
- function names
- architecture diagrams intended for developers

---

# Documentation Structure

User documentation should generally follow this structure.

1. Introduction
2. Product Overview
3. Getting Started
4. Main Interface Overview
5. Core Workflows
6. Feature Guides
7. Common Tasks
8. Best Practices
9. Limitations
10. Troubleshooting
11. Frequently Asked Questions
12. Glossary

Not every document must include all sections, but this structure should guide writing.

---

# Writing Style

Documentation should be:

- clear
- structured
- neutral
- instructional
- concise but complete

Avoid:

- informal language
- internal engineering terminology
- vague descriptions

Prefer:

- descriptive headings
- bullet lists
- numbered steps
- examples

---

# Visual References

When applicable, documentation should reference visible elements such as:

- buttons
- panels
- menus
- dialogs

Example:

"Click **Start Session** in the Diagnostics panel."

Use bold formatting for UI elements.

---

# Documentation Sources

Claude should use the following sources when generating user documentation:

task.md  
review_report.md  
test_report.md  
accepted product behavior  

Documentation must reflect **verified product behavior**, not assumptions.

---

# Documentation Maintenance

User documentation must be updated when:

- a new feature is added
- a user-visible behavior changes
- a configuration option changes
- a workflow changes

Documentation updates should be triggered by:

/UPDATE_USER_DOCS

---

# Documentation Quality Checklist

Before finalizing documentation, Claude must verify:

- the content is understandable for non-developers
- no internal code details are mentioned
- instructions are actionable
- examples are included where helpful
- limitations are documented
- troubleshooting guidance is present when relevant

---

# Final Principle

User documentation should help users succeed without needing to understand the system's internal implementation.

The goal is **clarity, usability, and confidence for the user**.