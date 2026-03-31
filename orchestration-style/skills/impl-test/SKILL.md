---
name: impl-test
description: Create test pseudocode first, then executable tests aligned to SPEC acceptance criteria.
user-invocable: true
disable-model-invocation: false
argument-hint: SPEC path, test framework, and target behavior.
---

# Purpose

Use this skill for test-first delivery in two phases: pseudocode, then runnable tests.

# Procedure

1. Derive cases from acceptance criteria.
2. Write pseudocode tests that define intent and edge cases.
3. Convert pseudocode into runnable tests.
4. Execute tests and summarize failures by behavior category.

# Output Template

- Criteria-to-test mapping
- Pseudocode status
- Runnable test status
- Failures and likely root causes
