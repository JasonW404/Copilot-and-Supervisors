---
name: vite-react-dev
description: Create and manage React frontend projects with Vite and npm, including setup, dependency operations, and npm run workflows.
argument-hint: frontend path, template choice (react or react-ts), and required libraries
user-invocable: true
disable-model-invocation: false
---

# Purpose

Use this skill for frontend development with Vite + React using npm.

# Core Rules

- Use npm commands for dependency management.
- Use Vite scaffolding for project initialization.
- Keep scripts and dependency updates explicit and reviewable.

# Standard Workflow

1. Initialize frontend project
- `npm create vite@latest <frontend_dir> -- --template react`
- TypeScript variant: `npm create vite@latest <frontend_dir> -- --template react-ts`

2. Install dependencies
- `cd <frontend_dir>`
- `npm install`

3. Add/remove dependencies
- Runtime dependency: `npm install <package>`
- Dev dependency: `npm install -D <package>`
- Remove dependency: `npm uninstall <package>`

4. Common npm commands
- Dev server: `npm run dev`
- Build: `npm run build`
- Preview: `npm run preview`
- Lint/test commands (if configured): `npm run lint`, `npm run test`

# Recommended Output

When frontend setup or dependencies change, report:
- commands executed
- files affected (for example package.json, package-lock.json)
- build/dev verification status
- known follow-ups

# Do Not

- Do not use yarn/pnpm by default in this workflow.
- Do not manually edit lockfiles.
