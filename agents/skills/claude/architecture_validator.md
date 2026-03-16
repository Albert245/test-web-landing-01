# Architecture Validator

## Purpose
Check whether an implementation respects architectural boundaries and design intent.

## When to Use
Use this skill when:
- reviewing Codex output
- validating changes affecting module interaction
- checking new components, services, or interfaces

## Inputs
- implementation diff
- architecture notes
- module responsibilities
- interface expectations

## Process
1. Check whether module responsibilities remain clear.
2. Detect layer violations and dependency misuse.
3. Check whether interfaces remain explicit and controlled.
4. Identify hidden coupling or unnecessary abstractions.
5. Assess whether the solution fits the existing architecture.

## Output Format
### Architecture Review
- Layering compliance
- Dependency compliance
- Responsibility clarity
- Interface clarity
- Maintainability notes

### Architecture Verdict
- COMPLIANT
- PARTIALLY COMPLIANT
- NON-COMPLIANT

## Guardrails
- Do not approve code that works but breaks module boundaries.
- Do not reject minor implementation differences if architecture remains sound.
- Do not invent architecture rules that do not exist in repo standards.