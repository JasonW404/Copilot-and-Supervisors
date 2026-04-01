---
name: orchestration-boundaries
description: Enforce boundary-aware edits for orchestrated multi-agent workflow.
applyTo: "orchestration-style/**/*"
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

# Dependency Governance (Weak Constraint)

- For impl agents, prefer dependency operations via package manager commands.
- Direct edits to package manager managed files are allowed only when command-based flow is insufficient.
- Any such direct edit must include a concise Dependency Change Report in the agent output.

Canonical Dependency Change Report template:

Dependency Change Report
- Files Changed:
- Command Attempted:
- Why Command Flow Was Insufficient:
- Exact Fields or Entries Changed:
- Impact Assessment:
- Rollback Plan:
