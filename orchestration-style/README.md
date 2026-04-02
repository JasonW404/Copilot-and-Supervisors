# Orchestration Style Design

## 1. Architecture Snapshot

| Layer        | Responsibility                                            | Current Implementation                                                                                    |
| ------------ | --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Instructions | Workspace-wide invariant rules                            | `.github/instructions/orchestration-boundaries.instructions.md`                                           |
| Agents       | Role, boundary, routing, handoff, collaboration contracts | `orchestrator`, `spec-plan`, `test-impl`, `proj-impl`                                                     |
| Skills       | Reusable execution methods and output templates           | `impl-spec`, `impl-test`, `impl-proj`, `run-test`, `uv-python-dev`, `vite-react-dev`, `fullstack-uv-vite` |

Core pattern: **Orchestrator + SubAgents + Method Skills**.

## 2. Agent Responsibilities

| Agent          | Role                         | Must Do                                                                         | Must Not Do                              |
| -------------- | ---------------------------- | ------------------------------------------------------------------------------- | ---------------------------------------- |
| `orchestrator` | User-facing coordinator      | Route tasks, invoke subagents, enforce loop closure, collect structured outputs | Bypass boundaries by default             |
| `spec-plan`    | Planning/SPEC agent          | Clarify requirements, produce and refine SPEC/PLAN docs                         | Implement src/tests code                 |
| `test-impl`    | Test implementation agent    | Write pseudocode + executable tests, classify failures, return diagnostics      | Modify `src/` or implement product logic |
| `proj-impl`    | Product implementation agent | Implement in `src/`, run validations, return residual risk                      | Modify `tests/`                          |

## 3. Skills and Method Ownership

- `impl-spec`: SPEC and planning artifact method.
- `impl-test`: test design and failure diagnostics method.
- `impl-proj`: incremental implementation and change-reporting method.
- `run-test`: test execution normalization method.
- `uv-python-dev`, `vite-react-dev`, `fullstack-uv-vite`: stack-specific setup and workflow methods.

Rule: **agents own governance; skills own procedure**.

## 4. Key Control Policies

1. Context minimization for delegation:
- Pass only objective, target files, acceptance criteria, and required prior outputs.
- Avoid full-history context inheritance.

2. Boundary enforcement:
- Planning in docs.
- Test implementation in `tests/`.
- Product implementation in `src/`.

3. Dependency governance (weak constraint):
- Prefer package manager commands.
- Direct edits to dependency-managed files only as fallback.
- Require `Dependency Change Report` when such files change.

4. Debug value intake:
- If debugging depends on runtime configuration, ask developer via question tool before guessing.

## 5. Handoff Entry Points

Configured handoffs in orchestrator:
- Start Build (autonomous loop)
- Start Writing Test Pseudocode
- Start Implementing Product Code
- Start Completing Executable Tests
- Start Final Documentation Sync

## 6. Workflow (Closed Loop)

```mermaid
flowchart TD

UD[User Description] --> O[Orchestrator]
O --> C{Select Subagent}

C -->|Unclear Requirements| P[spec-plan]
C -->|Need Test Implementation| T[test-impl]
C -->|Need Project Implementation| D[proj-impl]

subgraph Planning
P --> SPEC_IN["docs/projects/{project}/specs/{feature}.spec.md"]
P --> SPEC_DONE[Final SPEC/Plan/Changes Sync]
end

subgraph Testing
T --> TEST_DRAFT[tests pseudocode]
T --> TEST_REAL[tests executable]
end

subgraph Implementation
D --> SRC[src/]
end

SPEC_IN -.-> TEST_DRAFT -.-> SRC -.-> TEST_REAL
TEST_REAL -->|Run Tests| V{Tests Passed?}
V -->|Yes| SPEC_DONE
V -->|No| D
UD -.-> SPEC_IN
SPEC_DONE --> END[Task Finished]
```

## 7. Documentation Structure (Scalable, Easy to Index)

- `docs/README.md`
- `docs/projects/{project}/README.md`
- `docs/projects/{project}/specs/{feature}.spec.md`
- `docs/projects/{project}/plans/{feature}.plan.md`
- `docs/projects/{project}/changes/{feature}.changes.md`
- `docs/architecture/adr/ADR-{id}-{title}.md`

Indexing requirement:
- Keep global index and project index updated.
- Link related spec/plan/changes/adr documents bidirectionally.
