---
name: impl-test
description: Method template for two-phase test implementation and diagnostic reporting.
user-invocable: true
disable-model-invocation: false
argument-hint: SPEC path, test framework, and target behavior.
---

# Scope

This skill defines execution method only. Role boundaries and file permissions are defined by the active agent.

# Purpose

Use this skill for test-first delivery in two phases: pseudocode, then runnable tests.

# Inputs

- acceptance criteria list
- test target scope
- framework/runtime context

# Procedure

1. Derive cases from acceptance criteria.
2. Write pseudocode tests for happy path, negative path, and boundary path.
3. Convert pseudocode into runnable tests with deterministic assertions.
4. Execute smallest relevant scope first, then broaden to regression scope when needed.
5. Classify failures: requirement mismatch, implementation defect, test defect, or environment/tooling issue.

# Testing Principles

- Specification fidelity: every test maps to a requirement or risk.
- Determinism first: tests must be stable across environments and runs.
- Signal over volume: prioritize high-value scenarios over redundant cases.
- Isolation: each test should fail for one clear reason.
- Fast feedback: prefer narrower scope first, then broaden to regression coverage.

# Test Design Standards

- Build a traceability map: acceptance criteria -> test cases.
- Cover positive, negative, and boundary scenarios.
- Include contract checks (input/output invariants, error semantics).
- Verify side effects and state transitions when behavior requires it.
- Use clear Arrange/Act/Assert structure (or framework-equivalent pattern).
- Keep fixtures minimal; avoid hidden dependencies between tests.

# Suite Reliability Baseline

- Eliminate non-determinism sources where possible:
	- uncontrolled time
	- random seeds without control
	- network or external dependency instability
	- shared mutable global state
- Prefer explicit setup/teardown over order-dependent assumptions.
- Ensure assertions are specific and diagnostic.

# Flaky Test Handling

- If flakiness is suspected:
	- identify probable cause category
	- propose stabilization strategy
	- document confidence level and residual risk
- Retrying is last resort and must be justified and bounded.

# Diagnostics Template

- expected behavior
- actual behavior
- probable failure layer
- reproducibility notes
- recommended next action

# Output Template

- Criteria-to-test mapping
- Pseudocode status
- Runnable test status
- Failures and likely root causes
- Next recommended agent and reason
