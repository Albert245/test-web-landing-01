# ROADMAP_TEMPLATE.md
# Product Roadmap Template

This template defines how the **PM Agent** should structure a product roadmap.

A roadmap is a strategic document that describes:

- where the product is going
- which product capabilities should evolve
- what themes guide development
- what priorities exist over time

A roadmap should **guide development direction**, not list every task.

Detailed feature definitions should be placed in:

product_specs/

---

# Document Metadata

Product Name:  
Roadmap Period:  
Author:  
Created Date:  
Last Updated:  
Status: Draft / Active / Archived  

Related Documents:

- product specifications
- architecture references
- release documentation

---

# 1. Product Vision

Describe the long-term vision of the product.

Explain:

• what the product ultimately aims to become  
• what problems it aims to solve  
• what kind of users it serves  

Example:

"This platform aims to become a powerful diagnostics and analysis environment for engineers working with complex communication systems."

The vision should remain stable over time.

---

# 2. Strategic Goals

Define high-level goals for the roadmap period.

Goals should describe **product outcomes**, not individual features.

Examples:

• simplify diagnostics workflows  
• improve data visibility and analysis  
• enable automation of repetitive tasks  
• improve reliability and monitoring capabilities  

Goals should remain understandable without technical knowledge.

---

# 3. Product Principles

List guiding principles that influence product decisions.

Examples:

• prioritize clarity and usability  
• prefer modular features over monolithic tools  
• ensure workflows remain understandable  
• avoid unnecessary complexity  

These principles help maintain product consistency.

---

# 4. Current Product State

Describe the current capabilities of the product.

Include:

• key features already implemented  
• major strengths  
• known limitations  

Example:

Current strengths:

• real-time diagnostics monitoring  
• detailed log tracing  

Known limitations:

• limited filtering capabilities  
• limited data export workflows  

This section helps contextualize roadmap priorities.

---

# 5. Product Gaps

Identify areas where the product needs improvement.

Examples:

• missing workflow automation  
• limited data analysis tools  
• insufficient session organization features  

Product gaps should highlight **user pain points**.

---

# 6. Roadmap Themes

Roadmap themes group related features and improvements.

Themes represent **major areas of focus**.

Examples:

Diagnostics Experience  
Log Analysis  
Automation Tools  
Data Export & Integration  
Monitoring & Alerting  

Themes help organize roadmap direction.

---

# 7. Roadmap Phases

Divide the roadmap into phases or milestones.

Each phase should deliver **meaningful user value**.

Example:

Phase 1 – Diagnostics Workflow Improvements  
Phase 2 – Data Analysis Tools  
Phase 3 – Automation & Integration  

Each phase should be described clearly.

---

# Phase Structure

Each roadmap phase should include:

## Phase Name

Example:

Phase 1 – Diagnostics Workflow Improvements

## Objective

Explain what this phase aims to achieve.

Example:

Improve usability and efficiency of diagnostics workflows.

## Key Capabilities

List the main capabilities expected in this phase.

Example:

• session bookmarking  
• improved log filtering  
• better session navigation  

## Product Impact

Explain how users benefit from these improvements.

Example:

Users will be able to analyze diagnostics sessions more efficiently.

## Candidate Features

Reference possible product specifications.

Example:

product_specs/session_bookmarking.md  
product_specs/log_filtering.md  

These are not commitments but likely implementations.

---

# 8. Feature Candidates

Provide a list of potential features grouped by themes.

Example:

Diagnostics Experience:

• session bookmarking  
• session history navigation  
• quick session restart  

Log Analysis:

• advanced log filtering  
• message grouping  
• event highlighting  

Automation:

• rule-based triggers  
• session automation  
• scheduled diagnostics tasks  

Each feature should later become a **product spec** before implementation.

---

# 9. Dependencies and Constraints

Identify important constraints affecting roadmap execution.

Examples:

• architecture limitations  
• UI complexity concerns  
• integration requirements  
• testing infrastructure availability  

Dependencies help maintain realistic expectations.

---

# 10. Prioritization Considerations

Explain how priorities should be evaluated.

Possible criteria:

• user impact  
• workflow improvement  
• implementation complexity  
• strategic importance  
• alignment with product vision  

This helps maintain consistent prioritization decisions.

---

# 11. Risks

Describe potential risks for the roadmap.

Examples:

• feature overlap  
• increasing UI complexity  
• performance degradation  
• user confusion  

Identifying risks early helps prevent long-term problems.

---

# 12. Metrics for Success

Define how roadmap success can be evaluated.

Examples:

• reduction in time required for diagnostics analysis  
• improved usability feedback  
• fewer repeated manual workflows  
• increased feature adoption  

Metrics should reflect **user outcomes**, not internal implementation metrics.

---

# 13. Future Exploration

Identify areas that may be explored later but are not yet planned.

Examples:

• AI-assisted diagnostics analysis  
• collaborative session sharing  
• cloud-based session storage  

Exploration areas should remain flexible.

---

# 14. Relationship to Product Specs

The roadmap defines **strategic direction**.

Detailed feature definitions must be written in:

product_specs/

Example:

Roadmap theme:
Diagnostics Improvements

Product Specs:

product_specs/session_bookmarking.md  
product_specs/session_filtering.md  

The roadmap should not contain implementation detail.

---

# 15. Roadmap Maintenance

The roadmap should be updated when:

• major product direction changes  
• new strategic priorities appear  
• large features are completed  
• new product gaps are identified  

Roadmaps should evolve with the product.

---

# Writing Rules

The roadmap must:

• remain strategic rather than technical  
• avoid implementation details  
• describe product outcomes rather than engineering work  
• remain understandable to non-engineers  
• focus on user value  

---

# Definition of a Good Roadmap

A good roadmap helps answer:

• where the product is going  
• what areas are important next  
• why certain capabilities matter  
• how product value evolves over time  

If the roadmap reads like a task list, it is not a proper roadmap.