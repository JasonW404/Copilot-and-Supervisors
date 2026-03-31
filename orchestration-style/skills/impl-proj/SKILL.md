---
name: impl-proj
description: Implement feature code in source files while preserving test and SPEC contracts.
user-invocable: true
disable-model-invocation: false
argument-hint: SPEC criteria, current failing tests, and implementation target.
---

# Purpose

Use this skill to implement source code changes that satisfy tests and SPEC intent.

# Procedure

1. Map each failing behavior to source-level changes.
2. Implement minimal, reviewable increments.
3. Run tests and ensure no new regressions.
4. Report unresolved failures and next coding steps.

# Output Template

- Source changes
- Criteria coverage
- Test run summary
- Remaining work
