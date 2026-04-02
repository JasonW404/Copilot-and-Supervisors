---
name: impl-spec
description: Method template for structured SPEC and planning artifact production.
user-invocable: true
disable-model-invocation: false
argument-hint: Requirement, constraints, target domain, and output doc path.
---

# Scope

This skill defines execution method only. Role boundaries and permissions are defined by the active agent.

# Purpose

Create and maintain planning artifacts in a traceable, implementation-ready format.

# Inputs

- requirement summary
- constraints and non-goals
- architecture context
- existing docs paths

# Procedure

1. Clarify requirement boundaries, assumptions, and constraints.
2. Define explicit acceptance criteria with stable IDs (for example AC-01, AC-02).
3. Break work into implementation tasks and verification tasks.
4. Mark dependencies, parallelizable steps, and risk hotspots.
5. Capture decisions and tradeoffs in ADR-style notes when required.
6. Produce handoff-ready planning output for test and implementation phases.

# Artifact Pattern

Use a scalable but low-complexity structure:

- docs/README.md
- docs/projects/{project}/README.md
- docs/projects/{project}/specs/{feature}.spec.md
- docs/projects/{project}/plans/{feature}.plan.md
- docs/projects/{project}/changes/{feature}.changes.md
- docs/architecture/adr/ADR-{id}-{title}.md

Indexing rules:

- Keep one docs/README.md as the global navigation entry.
- Keep one projects/{project}/README.md as the project-level index.
- Every spec/plan/changes document must link to each other when related.
- Prefer flat files under specs/plans/changes per project before adding deeper nesting.

# Output Template

- Context summary
- Assumptions
- Acceptance criteria
- Task plan
- Risks and mitigations
- Verification checklist
- Open questions
