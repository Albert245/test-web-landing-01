# DOC_GENERATION_RULES.md
# Documentation Generation Rules

This document defines **when and how user documentation must be generated or updated**.

Documentation ensures that users can understand and operate the product without needing developer knowledge.

Documentation generation is handled by **Claude acting as the Documentation Author**.

Documentation must follow the standards defined in:

DOCUMENTATION_STANDARDS.md

and must use the following templates:

USER_MANUAL_TEMPLATE.md  
FEATURE_GUIDE_TEMPLATE.md  
RELEASE_NOTES_TEMPLATE.md

---

# Documentation Types

The system maintains several types of user-facing documentation.

### 1. Product Manual

Location:

docs/user/user_manual.md

Purpose:

Complete guide to the product including:

- overview
- onboarding
- workflows
- configuration
- troubleshooting

Generated using:

USER_MANUAL_TEMPLATE.md

---

### 2. Feature Guides

Location:

docs/user/feature_guides/

Each major feature must have its own guide.

Examples:

docs/user/feature_guides/diagnostics_sessions.md  
docs/user/feature_guides/log_filtering.md  

Generated using:

FEATURE_GUIDE_TEMPLATE.md

---

### 3. Release Documentation

Location:

RELEASES/release-XXXX/

Contains:

release_notes.md  
known_issues.md  
upgrade_notes.md  

Generated using:

RELEASE_NOTES_TEMPLATE.md

---

# Documentation Impact in Tasks

Each task specification must include a documentation impact section.

Example in task.md:

Documentation Impact:
- none
- update existing documentation
- create new feature documentation
- update user manual

Claude must determine documentation impact during task planning.

---

# Tasks That Require Documentation

Documentation must be generated or updated when a task introduces:

• new user-visible features  
• changes to existing workflows  
• new configuration options  
• changes in behavior visible to users  
• new UI panels or controls  
• new operational capabilities  

Documentation may not be required when:

• internal refactoring occurs  
• performance optimizations occur  
• internal architecture changes occur  
• bug fixes that do not affect user behavior occur  

Claude decides the final documentation impact.

---

# Documentation Generation Triggers

Documentation may be triggered by:

/GENERATE_USER_MANUAL  
/GENERATE_RELEASE_DOCS  
/UPDATE_USER_DOCS  

or automatically by the runner when tasks are completed.

---

# Feature Documentation Rule

When a task introduces a **new feature**, Claude must:

1. create a feature guide
2. place it under

docs/user/feature_guides/

Example:

docs/user/feature_guides/session_monitoring.md

The guide must follow:

FEATURE_GUIDE_TEMPLATE.md

---

# User Manual Updates

When a task changes user workflows, Claude must update:

docs/user/user_manual.md

Updates may include:

• new sections  
• updated instructions  
• revised configuration descriptions  
• new troubleshooting entries  

The manual must remain consistent with actual product behavior.

---

# Release Documentation

Every release must include documentation.

Example structure:

RELEASES/release-0003/

release_notes.md  
known_issues.md  
upgrade_notes.md  

Release documentation summarizes:

• new features  
• major improvements  
• behavioral changes  
• fixed issues  
• known limitations  

---

# Documentation Quality Rules

All generated documentation must:

• follow DOCUMENTATION_STANDARDS.md  
• avoid internal implementation details  
• describe only user-visible behavior  
• include practical examples  
• include troubleshooting guidance when relevant  

Documentation must always remain understandable by non-developers.

---

# Documentation Source of Truth

Claude must use the following sources when generating documentation:

task.md  
review_report.md  
test_report.md  

Documentation must reflect **verified system behavior**, not assumptions.

---

# Documentation Ownership

Claude acts as the **Documentation Author**.

Responsibilities include:

• generating feature guides  
• updating user manuals  
• writing release notes  
• maintaining documentation consistency  

Codex does not generate user documentation unless explicitly instructed.

---

# Final Principle

Documentation must evolve with the product.

Users should always be able to understand the product through the documentation without relying on developer assistance.