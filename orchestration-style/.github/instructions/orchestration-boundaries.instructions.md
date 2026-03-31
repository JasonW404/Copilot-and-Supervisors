---
name: orchestration-boundaries
description: Enforce boundary-aware edits for orchestrated multi-agent workflow.
applyTo: "set2-orchestration-style/**/*"
---

# Boundary Rules

- Planning work belongs to documentation files only.
- Test implementation belongs to tests/ only.
- Project implementation belongs to src/ only.
- If a task requires cross-boundary edits, escalate to orchestrator with a rationale instead of violating scope.

# Delegation Rules

- Use subagents for phase isolation.
- Pass minimal context when delegating.
- Return structured summaries containing changed files and unresolved issues.
