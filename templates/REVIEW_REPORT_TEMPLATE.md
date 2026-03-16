# REVIEW_REPORT_TEMPLATE.md
# Architecture and Implementation Review Report Template

This document records the **technical review performed by Claude (Architect Agent)** after implementation.

The purpose of the review is to verify:

- architectural compliance
- scope discipline
- correctness of implementation
- maintainability
- readiness for testing and documentation

Claude acts as the **final engineering authority** before a task proceeds to testing or completion.

---

# Task Metadata

Task ID:  
Task Folder:  

Related Documents:

TASKS/task-XXXX/task.md  
TASKS/task-XXXX/implementation_report.md  

Reviewer: Claude (Architect Agent)

Review Date:  

Current Task Status:


review


After review the status may become:


review → testing
review → revision_required


---

# Review Summary

Provide a short explanation of the change.

Focus on:

• what functionality was implemented  
• which modules were affected  
• whether the implementation matches the task intent  

Example:

"The implementation introduces session bookmarking functionality within the diagnostics module."

---

# Scope Compliance

Verify that the implementation respected task scope.

Questions to answer:

• Were only allowed files modified?  
• Were restricted files untouched?  
• Were new files allowed by scope rules?

Possible outcomes:


Scope Status: compliant


or


Scope Status: violation detected


If violations exist, describe them clearly.

---

# Architecture Compliance

Verify that the implementation respects architecture rules.

Check:

• module responsibilities  
• dependency direction  
• layer separation  
• interface boundaries  

Example:


Architecture Status: compliant


or


Architecture Status: violation detected


If architecture rules were violated, describe the issue.

---

# Functional Correctness

Verify that the implementation satisfies the requested functionality.

Questions:

• does the feature behave as intended?  
• does it solve the original problem?  
• are expected behaviors observable?

Possible outcomes:


Functionality Status: correct


or


Functionality Status: incomplete


If incomplete, explain missing behavior.

---

# Acceptance Criteria Verification

Check each acceptance criterion defined in the task specification.

Example format:


Criterion 1
Status: satisfied

Criterion 2
Status: satisfied

Criterion 3
Status: partially satisfied
Notes: requires additional validation


Acceptance criteria must be verified explicitly.

---

# Interface Validation

Review any new or modified public interfaces.

Check:

• input parameters  
• return values  
• error handling  
• backward compatibility  

Example:


Interface Status: stable


If compatibility risks exist, explain them.

---

# Maintainability Assessment

Evaluate maintainability of the change.

Consider:

• code readability  
• modularity  
• separation of concerns  
• complexity introduced  

Possible outcomes:


Maintainability: acceptable


or


Maintainability: improvement recommended


---

# Edge Case Coverage

Verify that important edge cases are handled.

Examples:

• invalid input  
• missing data  
• concurrent usage  
• unexpected states  

If gaps exist, list them.

Example:


Edge Case Coverage: partial


---

# Security and Safety Review

Evaluate potential safety or security concerns.

Examples:

• unsafe state transitions  
• data exposure risks  
• destructive operations without safeguards  

Example:


Security Review: no major concerns


---

# Performance Considerations

Check whether the change introduces performance risks.

Examples:

• heavy loops  
• unnecessary computation  
• large memory usage  

If no concerns exist:


Performance Impact: minimal


---

# Documentation Requirements

Identify documentation updates required after implementation.

Examples:

• new feature guide required  
• user manual update required  
• configuration documentation required  

Example:


Documentation Needed:

feature guide for session bookmarking


Documentation Agent will handle updates.

---

# Testing Requirements

Define testing expectations before completion.

Examples:

• unit tests required  
• integration tests required  
• manual workflow validation  

Example:


Testing Required:

bookmark session creation

bookmark removal

persistence verification


Testing Agent should perform these validations.

---

# Risks

Identify potential risks remaining after review.

Examples:

• scalability limitations  
• unclear UX behavior  
• technical debt introduced  

Example:


Risk: bookmark storage may need persistence layer later.


---

# Required Revisions (if any)

If issues were found, list required revisions.

Example:


improve error handling in session_manager

add validation for invalid session IDs


If no revision is required:


No revisions required.


---

# Follow-up Tasks (Optional)

Suggest additional improvements that may become future tasks.

Examples:

• performance optimization  
• UI improvements  
• additional automation features  

These suggestions are optional and not part of the current task.

---

# Final Verdict

Claude must issue one of the following verdicts.


APPROVED


Implementation meets requirements and may proceed to testing.


APPROVED WITH MINOR NOTES


Implementation is acceptable but minor improvements are suggested.


REVISION REQUIRED


Implementation must be corrected before proceeding.

---

# Task Status Update

Claude must update task status accordingly.

Possible transitions:


review → testing
review → revision_required


Only after testing and documentation updates may the task become:


completed


---

# Reviewer Signature

Reviewer:

Claude (Architect Agent)

Review Completed Date: