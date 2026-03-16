# PRODUCT_DISCOVERY_LOOP.md
# Continuous Product Discovery Loop

This document defines the **continuous product discovery process** used by the system.

The discovery loop ensures that product development remains driven by:

- real user needs
- observed product gaps
- workflow friction
- strategic roadmap direction

The goal of the discovery loop is to **identify the right problems before building solutions**.

The discovery loop is primarily owned by the **PM Agent**.

---

# Discovery Philosophy

The system should not build features randomly.

All development work should ideally follow this sequence:

Problem Discovery
↓
Product Understanding
↓
Feature Proposal
↓
Product Specification
↓
Architecture Planning
↓
Implementation

The discovery loop exists to continuously generate meaningful product opportunities.

---

# Discovery Triggers

Product discovery can be triggered by several sources.

### 1. User Feedback

Examples:

• user complaints  
• usability issues  
• feature requests  
• confusion about workflows  

User feedback often reveals gaps in the product experience.

---

### 2. Bug Patterns

Repeated bugs may reveal deeper product design issues.

Examples:

• repeated misuse of a feature  
• confusing UI flows  
• unclear system behavior  

Sometimes the correct solution is **product improvement**, not just a bug fix.

---

### 3. Workflow Friction

Discovery may identify workflows that require unnecessary effort.

Examples:

• too many manual steps  
• repeated configuration actions  
• difficult navigation  

Workflow friction indicates opportunities for improvement.

---

### 4. Documentation Gaps

Documentation issues may reveal missing product clarity.

Examples:

• users frequently ask the same question  
• documentation requires excessive explanation  
• users misunderstand features  

These may indicate product design problems.

---

### 5. Roadmap Exploration

Product discovery may also be proactive.

Examples:

• exploring new product capabilities  
• expanding the product ecosystem  
• enabling automation or integration features  

These discoveries come from strategic planning rather than user complaints.

---

# Discovery Inputs

The PM Agent may analyze the following inputs.

Sources may include:

User Feedback  
Bug Reports  
Support Requests  
Documentation Issues  
Feature Requests  
Workflow Observations  
Roadmap Goals  

The PM Agent must distinguish between:

Confirmed Evidence  
Assumptions  
Open Questions  

---

# Discovery Process

The discovery process consists of several stages.

---

# Stage 1: Observation

The PM Agent identifies signals that indicate potential product opportunities.

Examples:

• repeated user friction  
• inefficient workflows  
• missing capabilities  
• inconsistent product behavior  

At this stage the PM Agent should **not immediately propose a feature**.

Instead, the agent should focus on understanding the problem.

---

# Stage 2: Problem Framing

The PM Agent describes the problem clearly.

A good problem statement includes:

• the current situation  
• who is affected  
• why the problem matters  
• evidence supporting the problem  

Example:

Users cannot easily revisit previously analyzed sessions, making diagnostics investigations inefficient.

Problem framing should avoid proposing solutions too early.

---

# Stage 3: Opportunity Identification

The PM Agent identifies possible opportunities.

Examples:

• workflow improvements  
• new product capabilities  
• improved visibility tools  
• automation features  

At this stage the PM Agent may propose **multiple possible directions**.

---

# Stage 4: Feature Proposal

Once a meaningful opportunity is identified, the PM Agent creates a **feature proposal**.

This proposal should include:

Problem  
Target Users  
User Value  
Possible Workflow  

The proposal should remain high-level.

Implementation details must be avoided.

---

# Stage 5: Product Specification

If the feature proposal appears valuable, the PM Agent produces a full product specification.

The specification must follow:

PRODUCT_SPEC_TEMPLATE.md

The specification becomes the formal product definition.

---

# Stage 6: Architecture Handoff

After a product specification is written, it is handed to Claude.

Claude performs:

Architecture Analysis  
Task Planning  
Scope Definition  

Claude then creates implementation tasks.

---

# Stage 7: Implementation Pipeline

After task creation, the normal engineering workflow begins.

Pipeline:

Tasks
↓
Codex Implementation
↓
Review
↓
Testing
↓
Documentation Generation

The discovery loop then resumes.

---

# Continuous Feedback Loop

After features are implemented and released, new discovery signals may appear.

Examples:

• users struggle with the new feature  
• new workflow opportunities emerge  
• related capabilities become desirable  

These signals feed back into the discovery process.

This creates a continuous improvement cycle.

---

# Discovery Output Artifacts

The PM Agent may generate several artifacts during discovery.

Examples:

product_specs/<feature>.md  
roadmap/<roadmap>.md  
ux_flows/<flow>.md  

These artifacts guide future development.

---

# Discovery Boundaries

The PM Agent must avoid turning discovery into uncontrolled feature generation.

Discovery outputs must remain:

• problem-driven  
• clearly scoped  
• aligned with roadmap direction  

Random or speculative ideas without clear value should not proceed to product specification.

---

# Integration with Commands

The discovery loop may trigger several commands.

Examples:

/ANALYZE_PRODUCT_GAPS  
/PROPOSE_FEATURE  
/GENERATE_PRODUCT_SPEC  
/GENERATE_ROADMAP  

These commands convert discovery insights into structured artifacts.

---

# Integration with Roadmap

Discovery findings should influence the product roadmap.

When a new opportunity aligns with strategic goals, it may be added to:

roadmap/<roadmap>.md

The roadmap then guides future feature planning.

---

# Integration with Documentation

Documentation can also feed discovery.

Examples:

If user manuals require extensive explanation for a feature, this may indicate:

• a confusing workflow  
• poor feature discoverability  
• unnecessary complexity  

These signals should feed into the discovery process.

---

# Discovery Quality Principles

Good discovery must:

• focus on real user problems  
• avoid premature solutions  
• remain grounded in evidence  
• respect product strategy  

Discovery should improve product direction, not create noise.

---

# Signals That Discovery Is Working Well

The discovery loop is healthy when:

• features solve clear problems  
• documentation becomes simpler  
• workflows become easier to use  
• feature requests become more focused  
• product direction becomes clearer

---

# Final Principle

The discovery loop ensures the system builds **the right features**, not just more features.

A product evolves successfully when discovery, planning, implementation, and documentation work together in a continuous cycle.