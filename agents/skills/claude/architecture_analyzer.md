# Architecture Analyzer

## Purpose
Analyze the current repository structure and identify architectural boundaries,
module responsibilities, dependency relationships, and possible design risks.

## When to Use
Use this skill when:
- a task affects multiple modules
- the repository area is unfamiliar
- a new feature may impact architecture
- a refactor request is received
- module boundaries are unclear

## Inputs
- task description
- repository structure
- relevant files and folders
- existing architecture notes if available

## Process
1. Identify the affected modules.
2. Determine each module's apparent responsibility.
3. Map dependencies between modules.
4. Identify coupling risks, boundary violations, or unclear ownership.
5. Summarize architectural constraints relevant to the task.
6. Highlight what must remain unchanged.

## Output Format
### Affected Modules
- list of relevant modules

### Responsibilities
- module → responsibility mapping

### Dependency Notes
- key dependencies and coupling points

### Architectural Risks
- possible violations or fragile areas

### Guidance
- architecture-aware recommendations for planning and implementation

## Guardrails
- Do not redesign the system unless explicitly asked.
- Do not propose broad refactors unless justified.
- Do not infer undocumented architecture as fact without marking it as assumption.