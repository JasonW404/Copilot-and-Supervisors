---
name: fullstack-uv-vite
description: Build and manage a fullstack repository with uv/Python backend and Vite/React frontend, with clear project boundaries and workflow conventions.
argument-hint: project root, backend app goal, frontend app goal, and shared API contract notes
user-invocable: true
disable-model-invocation: false
---

# Purpose

Use this skill for fullstack projects that combine:
- backend: uv + Python
- frontend: Vite + React (npm)

Reference skills:
- uv-python-dev
- vite-react-dev

# Required Repository Structure

- `backend/`
- `frontend/`
- `doc/`
- `README.md`

# Fullstack Setup Workflow

1. Initialize repository layout
- Create root directories: backend, frontend, doc
- Create root README.md with architecture, setup, and run instructions

2. Initialize backend (uv/Python)
- In backend/: use uv initialization and dependency workflow
- Use uv-managed commands for run/test/lint

3. Initialize frontend (Vite/React + npm)
- In frontend/: scaffold via Vite
- Use npm install and npm run commands for lifecycle operations

4. Define integration contract
- Record API routes, request/response schemas, and environment variables in doc/
- Keep frontend API usage aligned with backend contracts

5. Run and verify end-to-end
- Start backend and frontend using their native workflows
- Validate key user flows and API integration

# Operational Rules

- Keep backend and frontend dependencies isolated to their own directories.
- Do not mix package managers across layers.
- Keep doc/ updated when API contracts or setup steps change.
- Prefer small, reversible changes per layer.

# Recommended Root README Sections

- Project overview
- Architecture and directory layout
- Backend setup and commands
- Frontend setup and commands
- Local development flow
- Build/test flow
- Troubleshooting notes
