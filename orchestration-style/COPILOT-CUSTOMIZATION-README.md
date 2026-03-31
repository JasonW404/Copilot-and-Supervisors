# Copilot Customization Pack for Orchestration Style

This folder contains a complete workspace-level customization pack for the one-main-three-worker architecture.

## What Is Implemented

- Custom agents:
  - agents/orchestrator.agent.md
  - agents/spec-plan.agent.md
  - agents/test-impl.agent.md
  - agents/proj-impl.agent.md
- Agent skills (canonical structure):
  - skills/impl-spec/SKILL.md
  - skills/impl-test/SKILL.md
  - skills/impl-proj/SKILL.md
  - skills/run-test/SKILL.md
- Boundary instruction file:
  - .github/instructions/orchestration-boundaries.instructions.md
- Workspace settings for discovery:
  - .vscode/settings.json

## Permission Model

- orchestrator: read/search + subagent delegation only
- spec-plan: read/search/edit for docs planning only
- test-impl: read/search/edit/runCommands for tests only
- proj-impl: read/search/edit/runCommands for source only

This follows least-privilege design and enforces role isolation through both tool scopes and in-agent constraints.

## How To Validate in VS Code

1. Open Chat Customizations editor.
2. Confirm all four agents are discovered.
3. Confirm four skills are discovered with valid names.
4. Run diagnostics if any file is skipped.
5. Start with orchestrator and provide a feature request.

## Notes

- Subagents are intentionally non-user-invocable.
- Subagents are configured with agents: [] to prevent recursive delegation.
- Orchestrator explicitly whitelists subagents and requests minimal delegation context.