---
name: uv-python-dev
description: Create and manage Python projects with uv, including initialization, dependency management, and common run/test workflows.
argument-hint: backend path, python version, and required packages
user-invocable: true
disable-model-invocation: false
---

# Purpose

Use this skill when working on Python backend development with uv.

# Core Rules

- Use uv as the single source of truth for Python environment and dependency management.
- Prefer command-based workflows over manual editing of pyproject.toml.
- Keep dependency changes minimal and explicit.

# Standard Workflow

1. Initialize project (if needed)
- `uv init <project_or_backend_dir>`
- If Python version must be pinned: configure and lock with uv-managed settings.

2. Add dependencies
- Runtime dependencies: `uv add <package>`
- Dev dependencies: `uv add --dev <package>`
- Upgrade intentionally: `uv add <package>@latest`

3. Sync environment
- `uv sync`

4. Run commands through uv
- Run app/module: `uv run python -m <module>`
- Run script: `uv run python <script.py>`
- Run tests: `uv run pytest`
- Run lint/format tools: `uv run <tool>`

5. Remove dependencies
- `uv remove <package>`

# Recommended Output

When dependency or environment changes are made, report:
- commands executed
- files affected
- lock/sync status
- rollback notes

# Do Not

- Do not switch to pip/venv workflows when uv is already chosen.
- Do not manually rewrite dependency sections when uv commands can do it.
