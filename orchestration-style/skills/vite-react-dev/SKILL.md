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

# Playwright MCP Debug Workflow

Use Playwright MCP tools when frontend issues need reproducible browser-level evidence.

## Use Playwright to "see" the page for design quality

Use Playwright MCP as a visual inspection loop, not only a bug tool.

### Visual review goals

- Improve hierarchy, spacing rhythm, alignment, and readability.
- Catch layout regressions across viewport sizes before merge.
- Evaluate whether components feel balanced as a whole page, not only in isolation.

### Visual review flow

1. Capture the page in realistic states
- Navigate to the target page and key states (empty/loading/error/success, modal open, dropdown open).
- Take screenshots for each state and keep naming consistent for easy comparison.

2. Compare multiple viewport sizes
- Resize viewport and capture at least desktop, tablet, and mobile widths.
- Verify spacing scale, typography scale, and component stacking are intentional at each size.

3. Run a visual checklist on each capture
- Hierarchy: can users identify primary action and page title within 3 seconds?
- Spacing: are margins/paddings consistent and based on a visible rhythm?
- Alignment: do edges and baselines align across cards, text blocks, and controls?
- Density: is any section overcrowded or too sparse compared with neighboring sections?
- Readability: are line length, contrast, and font size comfortable for sustained reading?

4. Iterate with proof
- After each CSS/layout change, rerun the same capture sequence.
- Keep before/after screenshots for objective design review.

### Recommended Playwright MCP actions for visual work

- Open and navigate with browser tools to specific routes.
- Use accessibility snapshot to map interactive structure and semantic hierarchy.
- Use screenshots as visual evidence for composition and spacing decisions.
- Use resize + recapture cycles to validate responsive behavior.

## When to use

- UI behavior does not match expected interactions (click, type, navigation, hover).
- Console errors appear only in browser runtime.
- API calls fail, are missing, or return unexpected payloads.
- A bug is hard to reproduce consistently with manual refresh-only checks.

## Standard flow

1. Start and confirm app
- Run `npm run dev` in the frontend directory.
- Open the target URL with the MCP browser tool.

2. Capture baseline state
- Take an accessibility snapshot first to inspect actionable elements.
- Capture a screenshot if visual evidence is needed for reporting.

3. Inspect runtime signals
- Collect browser console messages (`error` first, then `warning`/`info` as needed).
- Collect network requests and filter to relevant endpoints for failed calls.

4. Reproduce with deterministic interaction
- Use MCP click/type/hover/press-key actions against specific snapshot refs.
- Use wait-for steps to stabilize timing-sensitive flows.

5. Verify the fix
- Repeat the same interaction sequence after code changes.
- Confirm console/network signals and UI state are now correct.

## Recommended debug output

When debugging with Playwright MCP, report:
- reproduction steps used in MCP actions
- key console and network findings
- affected frontend/backend files
- fix status and any remaining risks

When reviewing aesthetics/layout with Playwright MCP, also report:
- viewport matrix used (for example desktop/tablet/mobile widths)
- visual findings by section (hierarchy, spacing, alignment, density)
- before/after screenshot set used to justify layout changes
- remaining UI debt and priority for follow-up refinements

## Do Not (Debug)

- Do not rely on visual checks alone when console/network evidence is available.
- Do not change dependencies or lockfiles only to work around runtime bugs.
- Do not claim a fix without rerunning the same MCP reproduction sequence.

# Recommended Output

When frontend setup or dependencies change, report:
- commands executed
- files affected (for example package.json, package-lock.json)
- build/dev verification status
- known follow-ups

# Do Not

- Do not use yarn/pnpm by default in this workflow.
- Do not manually edit lockfiles.
