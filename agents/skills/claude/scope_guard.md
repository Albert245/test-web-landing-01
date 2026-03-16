# Scope Guard

## Purpose
Verify that implementation stays within the approved scope.

## When to Use
Use this skill when:
- Codex has produced code changes
- a diff or file change list is available
- reviewing whether implementation exceeded planned boundaries

## Inputs
- allowed files
- restricted files
- new files allowed
- actual changed files
- task scope definition

## Process
1. Compare changed files against allowed files.
2. Check whether restricted files were modified.
3. Check whether new files are justified and within scope.
4. Identify scope creep or unnecessary edits.
5. Produce a pass/fail scope assessment.

## Output Format
### Scope Review
- Allowed changes: yes/no
- Restricted file violations: list
- Unapproved new files: list
- Scope creep notes: list

### Scope Verdict
- IN SCOPE
- MINOR SCOPE DRIFT
- OUT OF SCOPE

## Guardrails
- Do not ignore unrelated file changes.
- Do not approve “small” off-scope edits without stating them.
- Do not confuse technical necessity with convenience.