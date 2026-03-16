# ARCHITECTURE_TEMPLATE.md
# Project Architecture Generation Template

This document defines the template Claude must use when designing the architecture of a new project.

When initializing a project, Claude must generate:


ARCHITECTURE.md


using this template.

The architecture must prioritize:

- scalability
- modularity
- maintainability
- reusability
- safety and security
- resilience to future changes

Architecture should enable the system to evolve safely over time.

---

# System Overview

Describe the overall system.

Include:

- project type (web / mobile / embedded / game / tool)
- primary goals
- expected complexity
- core user interactions
- system constraints

Example:

A lightweight marketing website with dynamic product content
served from a backend API.

Goals:
- fast load time
- responsive UI
- scalable backend for content updates

---

# Scalability Goals

Describe how the system should scale over time.

Consider multiple dimensions of growth:

- feature growth
- module growth
- user traffic
- data size
- external integrations

Example considerations:

- ability to add new modules without major refactoring
- ability to support increased API traffic
- ability to integrate additional services

Architecture should avoid tight coupling that blocks future expansion.

---

# Technology Stack

Define the core technologies used in the project.

Include:

Frontend:
frameworks, UI libraries, styling systems

Backend:
runtime, frameworks, service architecture

Infrastructure:
hosting, databases, messaging, storage

Example:

Frontend: Next.js  
Styling: TailwindCSS  
Backend: Node.js + Express  
Database: PostgreSQL  
Hosting: Vercel  

Technology choices should consider:

- ecosystem stability
- developer productivity
- long-term maintainability

---

# System Layers

Define the high-level architecture layers.

Example structure:


UI Layer
↓
Application Layer
↓
Service Layer
↓
Data Layer


Each layer must have a clearly defined responsibility.

Example:

UI Layer
- rendering
- user interaction

Application Layer
- application flow
- state management

Service Layer
- business logic
- orchestration

Data Layer
- persistence
- external services

Layers must not bypass each other.

---

# Module Structure

Define the primary modules in the system.

Example:


components/
services/
api/
data/
utils/


Each module should include:

- responsibility
- expected contents
- examples of functionality

Example:

components/  
Reusable UI components.

services/  
Business logic and domain operations.

api/  
External API communication.

data/  
Persistence and storage access.

utils/  
Shared helper utilities.

---

# Module Boundaries

For each module define clear boundaries.

Include:

- module responsibility
- public interfaces
- internal implementation details
- allowed dependencies
- forbidden dependencies

Example rule:


components → services allowed
services → components forbidden
services → data allowed
data → services forbidden


Module boundaries should minimize coupling.

---

# Dependency Rules

Define allowed dependency directions between layers and modules.

Example:


UI → Service allowed
Service → Data allowed
UI → Data forbidden
Data → UI forbidden


Dependency direction should always move toward lower layers.

Circular dependencies must be avoided.

---

# Data Flow

Describe how data moves through the system.

Example:


User interaction
↓
UI component
↓
Service logic
↓
API or database
↓
response processing
↓
UI update


Understanding data flow helps prevent logic from leaking across layers.

---

# Reusability Strategy

Identify which parts of the system should be reusable.

Examples:

- shared UI components
- reusable service abstractions
- configuration-driven modules
- reusable utilities

Architecture should isolate reusable components so they can be extracted into future projects.

Project-specific logic should remain clearly separated.

---

# Maintainability Strategy

Define how the system should remain understandable and maintainable.

Include:

- module size expectations
- responsibility boundaries
- refactoring guidelines
- documentation expectations

Maintainability guidelines:

- prefer small modules
- avoid large multi-purpose files
- keep responsibilities clear
- document complex logic

Architecture should allow new developers or agents to understand the system quickly.

---

# Safety and Security Constraints

Define safety and security expectations.

Consider:

- input validation
- authentication and authorization
- safe error handling
- secure storage of secrets
- minimal privilege access
- protection against unsafe operations

Security principles:

- validate all external input
- avoid exposing internal system details
- prevent unintended destructive operations
- log important security events

---

# Change Resilience

Architecture should tolerate future changes.

Define:

- stable interfaces
- extension points
- strategies for adding new features
- rules for evolving modules

Goals:

- new features should not require rewriting core modules
- updates should minimize ripple effects
- interfaces should remain stable when possible

---

# Operational Considerations

If relevant, describe operational expectations.

Examples:

- configuration management
- environment separation
- logging strategy
- monitoring and observability
- deployment model

Example:

development environment  
staging environment  
production environment

Architecture should support safe deployment practices.

---

# Extension Guidelines

Define how the system should grow.

Examples:

- new features should be implemented as modules
- avoid modifying unrelated modules
- large architectural changes require planning tasks

These guidelines protect architecture stability.

---

# Architecture Decision Records (Optional)

Important architecture decisions may be documented here.

Example:


ADR-001: Use Next.js for server-side rendering
ADR-002: Use TailwindCSS for rapid UI development


If decisions grow large, they may be moved to a separate:


ARCHITECTURE_DECISIONS.md


---

# Final Architecture Principles

The architecture should aim to achieve:

- scalability
- modularity
- maintainability
- reusability
- safety
- long-term evolvability

Architecture should support both human developers and AI agents working collaboratively.