> **Status: Planned.** This page is a proposal; mode names, commands and capabilities are subject to design and validation.

## Goal

Provide two distinct execution modes for the different needs of automated pipelines and test development. CI mode prioritizes fast, repeatable unattended execution. Debug mode provides helpers and visibility to create, investigate and repair tests.

Modes are independent of test type and runner: both should work with functional tests and full E2E tests, and with Cypress and Playwright. Choosing a mode does not itself determine whether external services are mocked. Functional tests should isolate external dependencies; release E2E tests can exercise real integrations in an appropriate environment.

## Proposed behavior

| Area | CI mode | Debug mode |
| --- | --- | --- |
| Goal | Fast, reliable feedback and predictable resource use | Understand behavior and develop or troubleshoot tests |
| Execution | Unattended, noninteractive, optimized for the available environment | Interactive or focused reruns, with optional pauses and live inspection |
| Diagnostics | Concise output and useful failure artifacts; avoid unnecessary overhead | Richer logs, traces, screenshots, DOM snapshots and optional retained state |
| Async behavior | Use reliable, bounded synchronization required by the test | Add opt-in probes and diagnostics to inspect asynchronous work and readiness |
| Coverage | Preserve required full-stack collection and validity checks | Preserve equivalent coverage semantics; show diagnostic limitations explicitly |

## CI mode

- Minimize avoidable startup, instrumentation and artifact overhead, while retaining required tests, assertions, coverage and failure evidence.
- Support unattended execution, bounded resources and timeouts, clear exit codes and concise machine-readable results.
- Measure execution time and resource use against a documented baseline before and after optimizations. Do not trade correctness or coverage validity for speed.
- Capture enough evidence to diagnose a failure and make a focused Debug rerun possible.

## Debug mode

- Provide development helpers for inspecting asynchronous behavior: bounded probes for relevant requests, DOM/application state, and, where supported, background work such as queues. Report what was observed and why a wait timed out. Network idle alone is not proof that an operation completed correctly.
- Explore focused test reruns, live browser inspection, optional pauses, verbose application and runner logs, request diagnostics, screenshots, traces and HTML snapshots. Determine availability for each runner.
- Allow optional retention of the environment and artifacts for investigation, with explicit cleanup and protection against stale state affecting later runs.
- Investigate debugger integration separately, including whether PHP step debugging can coexist with coverage collectors. Document supported combinations and limitations rather than assuming compatibility.
- Bound diagnostic collection and avoid exposing credentials or sensitive data in logs and artifacts.

## Shared contract and configuration

The same selected tests, fixtures, assertions, coverage scope and success/failure semantics should apply in either mode unless a user explicitly changes a test option. Diagnostic timing can affect races; compare behavior and investigate differences rather than assuming identical execution. Both modes retain source preservation, run isolation, cleanup, and stale or incomplete coverage checks.

Define an explicit mode selector and document defaults, configuration precedence and per-run overrides. Record the effective mode and relevant options in run metadata so results are reproducible. Preserve existing command behavior or provide a documented migration. Exact CLI syntax and defaults remain open design decisions.

## Delivery and validation

1. Inventory current execution, instrumentation and diagnostics for both runners; benchmark the existing baseline.
2. Define the mode contract, configuration, compatibility and failure-artifact policy.
3. Implement CI optimizations and Debug helpers incrementally, including asynchronous probes and cleanup.
4. Qualify both modes using representative functional and E2E scenarios with Cypress and Playwright. Compare outcomes and coverage for the same deterministic inputs; test failures, timeouts, interrupted runs and recovery.
5. Publish practical examples and measured performance results, including known overhead and runner-specific limitations.

## Acceptance criteria

- [ ] Users can select and identify the effective mode, with documented defaults and overrides.
- [ ] CI mode runs unattended and demonstrates measured performance improvements without weakening required validation or coverage.
- [ ] Debug mode provides documented asynchronous probes and useful diagnostic helpers with bounded waits and actionable failure output.
- [ ] Both modes support Cypress and Playwright and can be applied to functional and E2E workflows.
- [ ] Equivalent scenarios preserve test outcomes and coverage semantics across modes; differences and unsupported combinations are documented.
- [ ] Failures, interruptions, cleanup and reruns do not silently reuse stale data; retained state is explicit.
- [ ] Artifact handling, privacy, debugger compatibility and performance costs are documented.

## Related roadmap items

- [Roadmap](Roadmap)
- [Telemetry and performance auditing](Telemetry-and-Performance)
- [Coverage diagnostics for failed runs](Coverage-Diagnostics-for-Failed-Runs)
- [Branching](Branching)
