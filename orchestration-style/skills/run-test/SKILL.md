---
name: run-test
description: Method template for executing tests and normalizing diagnostics for orchestration loops.
user-invocable: true
disable-model-invocation: false
argument-hint: Test command, scope, and optional filter pattern.
---

# Scope

This skill defines execution method only. Role boundaries and file permissions are defined by the active agent.

# Purpose

Use this skill to execute tests consistently and feed clear failure data back to orchestrator.

# Inputs

- test target scope
- preferred command/runtime
- rerun constraints

# Procedure

1. Detect and run the smallest relevant test scope first.
2. If needed, run broader suites to detect regressions.
3. Normalize failures into concise, behavior-first diagnostics.
4. Return rerun command, confidence notes, and recommended next phase.

# Diagnostics Normalization

- group failures by behavior domain
- separate deterministic failures from environment-sensitive failures
- include minimal reproducible rerun command

# Output Template

- Commands executed
- Pass/fail counts
- Top failure groups
- Suggested next action
- Rerun command
