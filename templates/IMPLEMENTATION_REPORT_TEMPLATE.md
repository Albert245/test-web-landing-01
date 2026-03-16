# IMPLEMENTATION_REPORT_TEMPLATE.md
# Implementation Report Template

This document records the implementation details of a completed task.

The implementation report is created by **Codex (Implementation Agent)** after completing a task.

The purpose of this report is to provide:

- traceability of code changes
- confirmation of scope compliance
- context for architecture review
- information for testing
- information for documentation generation

The report must be clear, honest, and structured.

---

# Task Metadata

Task ID:  
Task Folder:  
Related Task Spec: TASKS/task-XXXX/task.md  

Implementation Agent: Codex  
Report Author:  

Implementation Date:  

Task Status After Implementation:


planned → in_progress → review


Codex must set the task status to **review** after completing implementation.

---

# Implementation Summary

Provide a short summary of the work performed.

Explain:

• what was implemented  
• what behavior changed  
• what functionality was introduced  

Avoid repeating the entire task specification.

Focus on **what actually changed in the codebase**.

Example:

"This task implemented session bookmarking functionality in the diagnostics module."

---

# Scope Compliance

Confirm whether the implementation remained within the scope defined in the task specification.

Allowed files modified:

- file path
- file path

New files created:

- file path
- file path

Restricted files untouched:

- confirm restricted files were not modified

If any off-scope change was required, explain why.

---

# Files Modified

List all modified files.

Format:


file_path
type of change (modified / refactored / extended)
short description


Example:


src/diagnostics/session_manager.py
modified
added bookmark_session() function


---

# New Files Created

List all new files introduced by the implementation.

Format:


file_path
purpose


Example:


src/diagnostics/session_bookmark_store.py
handles bookmark persistence


---

# Code Structure Changes

Explain structural changes introduced by the implementation.

Examples:

• new modules  
• new classes  
• new public interfaces  
• major refactoring  

If the task required only small changes, state that clearly.

Example:

"No structural changes were introduced. The implementation modifies existing session handling logic."

---

# Interface Changes

Describe any changes to:

• public APIs  
• function signatures  
• configuration options  
• data formats  

Example:


function added:
bookmark_session(session_id)


If no interface changes occurred, explicitly state:

"No external interfaces were modified."

---

# Behavioral Changes

Describe observable system behavior changes.

Examples:

• new UI actions  
• new commands  
• changed system responses  

Example:

Users can now mark diagnostics sessions as bookmarked.

---

# Acceptance Criteria Check

Verify each acceptance criterion defined in the task specification.

Example format:


Criterion 1
Status: satisfied

Criterion 2
Status: satisfied

Criterion 3
Status: partially satisfied
Explanation: edge case requires follow-up task


Codex must not mark tasks as complete if acceptance criteria are not satisfied.

---

# Edge Cases Considered

List important edge cases handled during implementation.

Examples:

• invalid inputs  
• missing data  
• concurrency risks  
• error handling  

Example:

Handled case where bookmarked session no longer exists.

---

# Tests

Describe testing performed or updated.

Sections may include:

### Existing Tests Updated

List tests modified to reflect new behavior.

### New Tests Added

List new test files or test cases.

### Manual Tests Performed

Describe any manual verification steps.

Example:

Started diagnostics session → bookmarked session → verified session appears in saved list.

---

# Known Limitations

Document any limitations discovered during implementation.

Examples:

• partial feature coverage  
• performance considerations  
• temporary workarounds  

Example:

Bookmark persistence currently relies on in-memory storage.

---

# Assumptions

List assumptions made during implementation.

Example:

Assumed diagnostics sessions always have unique identifiers.

Assumptions help Claude verify correctness.

---

# Risks

Identify potential technical risks.

Examples:

• future scalability concerns  
• coupling between modules  
• performance impact  

Example:

Large numbers of bookmarks may affect session list rendering performance.

---

# Follow-up Suggestions

Suggest possible follow-up tasks.

Examples:

• performance optimization  
• additional UI controls  
• extended filtering  

These suggestions do not automatically create tasks.

Claude decides whether to convert them into tasks.

---

# Documentation Impact

Explain whether documentation updates are required.

Possible cases:

• feature guide required  
• user manual update required  
• configuration documentation required  

Example:

Feature guide needed for session bookmarking.

---

# Architecture Impact

Explain whether the change impacts architecture.

Possible outcomes:

• no architecture impact  
• minor module extension  
• significant structural change

Claude must verify architecture compliance during review.

---

# Definition of Done Confirmation

Confirm that the implementation satisfies repository Definition of Done requirements.

Checklist:

- implementation completed
- changes remain within scope
- acceptance criteria verified
- tests updated or added where needed
- documentation impact identified
- implementation report created

Codex must not mark the task complete.

Only Claude may finalize the task.

---

# Final Implementation Status

Status after implementation:


review


The task is now ready for **Claude review**.