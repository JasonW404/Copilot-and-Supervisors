---
name: impl-proj
description: Method template for incremental source implementation aligned with SPEC and test intent.
user-invocable: true
disable-model-invocation: false
argument-hint: SPEC criteria, current failing tests, and implementation target.
---

# Scope

This skill defines execution method only. Role boundaries and file permissions are defined by the active agent.

# Purpose

Use this skill to implement source code changes that satisfy tests and SPEC intent.

# Inputs

- acceptance criteria and constraints
- known failing scenarios
- impacted module hints

# Procedure

1. Map each failing behavior to source-level changes.
2. Identify impacted dependencies and regression surfaces.
3. Implement minimal, reviewable increments.
4. Run relevant tests and ensure no new regressions.
5. Report unresolved failures, risks, and next coding steps.

# Engineering Method

- Correctness first: implement behavior that matches acceptance criteria and invariants.
- Small, reversible increments: prefer narrow diffs that are easy to review.
- Explicit contracts: keep function boundaries and data contracts stable.
- Simplicity over cleverness.

# Architecture and Code Quality

- Reuse existing patterns before introducing new abstractions.
- Keep modules cohesive and reduce cross-module coupling.
- Separate domain logic from framework glue code when possible.

# Reliability, Security, and Performance Baseline

- Handle edge cases: empty input, nullish values, invalid states, and boundaries.
- Validate and sanitize untrusted input.
- Avoid obvious performance regressions.
- Preserve observability with meaningful logs and clear error messages.

# Dependency Change Reporting

If dependency/tooling files are changed, include:

Dependency Change Report
- Files Changed:
- Command Attempted:
- Why Command Flow Was Insufficient:
- Exact Fields or Entries Changed:
- Impact Assessment:
- Rollback Plan:

# Output Template

- Source changes
- Criteria coverage
- Test run summary
- Remaining work
- Dependency Change Report (if applicable)
