---
name: run-test
description: Run repository tests, normalize outputs, and provide actionable diagnostics for orchestrated loops.
user-invocable: true
disable-model-invocation: false
argument-hint: Test command, scope, and optional filter pattern.
---

# Purpose

Use this skill to execute tests consistently and feed clear failure data back to orchestrator.

# Procedure

1. Detect and run the smallest relevant test scope first.
2. If needed, run broader suites to detect regressions.
3. Normalize failures into concise, behavior-first diagnostics.
4. Return rerun command and confidence notes.

# Output Template

- Commands executed
- Pass/fail counts
- Top failure groups
- Suggested next action
