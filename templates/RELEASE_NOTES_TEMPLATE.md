# RELEASE_NOTES_TEMPLATE.md
# Release Notes Template

Release notes communicate **what changed in a product version**.

The purpose of release notes is to help users understand:

- new capabilities
- improvements
- bug fixes
- behavior changes
- migration requirements

Release notes must be **user-focused** and must not expose internal implementation details.

Technical code changes belong in engineering documentation, not release notes.

---

# Release Metadata

Product Name:  
Release Version:  
Release Date:  

Release Type:

- Major Release
- Minor Release
- Patch Release

Summary:

Provide a short overview of what this release focuses on.

Example:

"This release improves diagnostics workflows and introduces session bookmarking functionality."

---

# Highlights

Describe the most important changes in this release.

Focus on features that significantly improve the user experience.

Example:

• New diagnostics session bookmarking  
• Improved log filtering performance  
• Enhanced session navigation  

Highlights help users quickly understand the value of the release.

---

# New Features

Describe newly introduced features.

For each feature include:

Feature Name  
Short Description  
User Benefit  

Example:

### Session Bookmarking

Users can now bookmark diagnostics sessions to easily revisit important analysis points.

Benefit:

Users can quickly access important sessions without searching through historical logs.

If a feature guide exists, reference it:

See also:

docs/user/feature_guides/session_bookmarking.md

---

# Improvements

Describe enhancements to existing functionality.

Examples:

• performance improvements  
• usability improvements  
• workflow simplifications  

Example:

### Faster Log Filtering

Log filtering now processes large datasets more efficiently, improving responsiveness during diagnostics analysis.

---

# Bug Fixes

Describe issues resolved in this release.

Focus on user-visible fixes.

Example format:

### Fixed Session Navigation Bug

Resolved an issue where switching between diagnostics sessions sometimes displayed incorrect log entries.

---

# Behavior Changes

Describe changes that alter existing product behavior.

Example:

### Updated Session Sorting

Diagnostics sessions are now sorted by most recent activity by default.

Explain how users may notice the change.

---

# Breaking Changes

Document any changes that may require user action.

Examples:

• removed features  
• changed configuration behavior  
• incompatible API changes  

Example:

### Configuration Format Update

Session configuration files now use a new format.

Users upgrading from earlier versions must update existing configuration files.

Provide migration guidance if necessary.

---

# Migration Guide

If breaking changes exist, provide upgrade instructions.

Example:

Steps to update configuration format:

1. Export existing session settings
2. Convert configuration to new format
3. Restart diagnostics service

Migration instructions should be simple and clear.

---

# Deprecations

List features scheduled for removal in future versions.

Example:

### Legacy Session Export

The legacy session export format is now deprecated and will be removed in a future release.

Users should migrate to the new export system.

---

# Security Updates

If applicable, document security-related improvements.

Examples:

• authentication improvements  
• data protection changes  
• vulnerability fixes  

Example:

Improved validation for diagnostics command inputs.

---

# Performance Improvements

Describe improvements affecting performance.

Examples:

• faster data processing  
• reduced memory usage  
• optimized workflows  

Example:

Diagnostics session loading time reduced by approximately 30%.

---

# Known Issues

Document known problems that are not yet resolved.

Example:

### Large Bookmark Lists

Users with extremely large numbers of bookmarked sessions may experience slower navigation performance.

A fix is planned for a future release.

---

# Documentation Updates

List documentation changes introduced with the release.

Examples:

• new feature guides  
• updated user manual sections  

Example:

Added feature guide:

docs/user/feature_guides/session_bookmarking.md

Updated user manual sections:

Diagnostics Workflows

---

# Related Tasks

Optionally reference internal tasks associated with the release.

Example:

TASKS/task-0007  
TASKS/task-0008  

This helps maintain traceability between development work and releases.

---

# Upgrade Recommendation

Provide guidance to users.

Examples:

• recommended upgrade  
• optional upgrade  
• urgent security upgrade  

Example:

This release is recommended for all users working with diagnostics sessions.

---

# Full Change Summary

Provide a compact list of changes.

Example:

New Features:

• Session bookmarking

Improvements:

• Faster log filtering

Bug Fixes:

• Session navigation issue resolved

Behavior Changes:

• Updated session sorting order

---

# Support

Provide guidance if users encounter issues after upgrading.

Example:

If you experience issues after upgrading, please check the updated documentation or contact support.

---

# End of Release Notes