# TEST_REPORT_TEMPLATE.md
# Test Validation Report Template

This document records the testing results for a completed implementation task.

The test report is produced by the **Testing Agent** after Claude has completed
the architecture and implementation review.

The purpose of this report is to verify:

- functional correctness
- acceptance criteria validation
- edge case handling
- system stability
- readiness for release

Testing ensures that implemented behavior works as expected in real usage.

---

# Task Metadata

Task ID:  
Task Folder:  

Related Documents:

TASKS/task-XXXX/task.md  
TASKS/task-XXXX/implementation_report.md  
TASKS/task-XXXX/review_report.md  

Testing Agent:  

Test Date:  

Current Task Status:

review → testing

After testing, status may become:

testing → completed  
testing → revision_required

---

# Test Summary

Provide a short description of what was tested.

Explain:

• which functionality was tested  
• what workflows were verified  
• what environments were used  

Example:

"Diagnostics session bookmarking functionality was tested across session creation, bookmarking, retrieval, and deletion workflows."

---

# Test Environment

Describe the environment used during testing.

Example format:

System Environment:

Operating System:  
Runtime / Platform:  
Application Version:  

Dependencies:

• database type  
• external services  
• test datasets  

Example:

Operating System: Linux  
Runtime: Python 3.11  
Database: SQLite (test instance)

---

# Test Scope

Describe what areas of the system were tested.

Examples:

• feature workflows  
• API endpoints  
• UI interactions  
• command behavior  
• integration points  

Example:

Scope includes session bookmarking workflow and diagnostics session navigation.

---

# Acceptance Criteria Validation

Verify each acceptance criterion defined in the task specification.

Format:

Criterion 1  
Status: passed

Criterion 2  
Status: passed

Criterion 3  
Status: failed  
Notes: bookmark removal did not update UI list

Acceptance criteria must be validated individually.

---

# Functional Test Cases

Describe core functionality tests.

Format:

Test Case Name:  
Purpose:  
Steps:  
Expected Result:  
Actual Result:  
Status: passed / failed

Example:

Test Case Name: Bookmark Session

Purpose: Verify users can bookmark a diagnostics session.

Steps:
1. Start diagnostics session
2. Click "Bookmark Session"

Expected Result:
Session appears in Saved Sessions list.

Actual Result:
Session successfully added to Saved Sessions.

Status: passed

---

# Integration Tests

Describe tests involving multiple system components.

Examples:

• database integration  
• API communication  
• background processes  

Example:

Tested interaction between session manager and bookmark storage module.

Status: passed

---

# Edge Case Testing

Test unusual or boundary situations.

Examples:

• invalid inputs  
• missing data  
• duplicate entries  
• system restart  

Example:

Test Case: Bookmark non-existent session  
Expected: operation rejected  
Actual: correct error returned

Status: passed

---

# Error Handling Tests

Verify system behavior during errors.

Examples:

• invalid commands  
• missing resources  
• failed operations  

Example:

Test Case: Remove bookmark for invalid session ID  
Result: proper error message returned

Status: passed

---

# Performance Observations

If relevant, describe performance behavior.

Examples:

• response latency  
• memory usage  
• large dataset behavior  

Example:

Bookmark retrieval remains responsive with 500 saved sessions.

If no performance concerns were observed, state:

"No significant performance issues observed."

---

# Stability Observations

Evaluate system stability.

Examples:

• crashes  
• unexpected states  
• resource leaks  

Example:

System remained stable during repeated bookmarking operations.

---

# Security and Safety Checks

Verify that the feature does not introduce unsafe behavior.

Examples:

• unauthorized actions  
• destructive operations without confirmation  
• sensitive data exposure  

Example:

Bookmark feature does not expose session data externally.

---

# Regression Testing

Verify that existing functionality still works.

Examples:

• diagnostics session creation  
• session navigation  
• log viewing  

Example:

All previously existing diagnostics session features remain functional.

Status: passed

---

# Known Issues

Document any issues discovered during testing.

Format:

Issue:  
Description:  
Severity: low / medium / high  
Recommended Action:

Example:

Issue: bookmark removal UI delay  
Severity: low  
Action: investigate UI refresh behavior

---

# Testing Coverage Summary

Summarize testing coverage.

Example:

Functional workflows: tested  
Edge cases: tested  
Integration points: tested  
Regression checks: performed

---

# Release Readiness Assessment

Determine whether the feature is ready for release.

Possible outcomes:

READY FOR RELEASE

or

REQUIRES FIXES

Explain if fixes are required.

---

# Follow-up Recommendations

Suggest potential improvements.

Examples:

• additional stress testing  
• UI usability improvements  
• automated tests  

These suggestions do not block completion.

---

# Final Test Verdict

Testing result must be one of:

PASSED

or

FAILED

---

# Task Status Update

Testing Agent should update task status accordingly.

Possible transitions:

testing → completed

or

testing → revision_required

Only after successful testing may the task be marked as completed.

---

# Tester Signature

Testing Agent:

Test Completed Date: