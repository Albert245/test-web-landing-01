# Documentation Enforcer

## Purpose
Ensure that code changes include the required documentation and descriptive clarity.

## When to Use
Use this skill when:
- new files are added
- public functions or modules are introduced
- architecture-sensitive changes are made
- reviewing final readiness

## Inputs
- changed files
- repo documentation standards
- public APIs added or modified
- module responsibilities

## Process
1. Check whether new modules have clear purpose descriptions.
2. Check whether public functions/classes have docstrings if required.
3. Check whether important behavioral changes are documented.
4. Check whether interface assumptions are visible.
5. Report missing documentation obligations.

## Output Format
### Documentation Review
- Missing module descriptions
- Missing function/class descriptions
- Missing contract notes
- Missing change notes

### Documentation Verdict
- COMPLETE
- PARTIALLY COMPLETE
- INCOMPLETE

## Guardrails
- Do not require excessive documentation for trivial internal changes.
- Do not ignore missing docs for public-facing or architecture-relevant code.
- Follow repository standards, not personal preference.