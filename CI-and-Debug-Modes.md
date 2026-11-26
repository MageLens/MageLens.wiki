> **Status: Planned.** This page is a proposal; mode names, commands and capabilities are subject to design and validation.

## Goal

Provide two distinct execution modes for the different needs of automated pipelines and test development. **Fast (CI) mode** prioritizes efficient, repeatable execution and runs Magento in **`production` mode**. **Debug mode** supports **test-driven development with an LLM (LLM-to-TDD)** and runs Magento in **`developer` mode**, providing the feedback and visibility needed to write tests, investigate failures and verify implementation changes.

MageLens's own CI must exercise both modes, with **50% of Magento-backed test executions in Fast/production mode and 50% in Debug/developer mode**.

Modes are independent of test type and runner: both should work with functional tests and full E2E tests, and with Cypress and Playwright. Choosing a mode does not itself determine whether external services are mocked. Functional tests should isolate external dependencies; release E2E tests can exercise real integrations in an appropriate environment.

## Proposed behavior

| Area | Fast (CI) mode | Debug mode |
| --- | --- | --- |
| Goal | Fast, reliable feedback and predictable resource use | LLM-to-TDD: develop tests and implementation through repeated, evidence-based feedback |
| Magento runtime mode | `production` | `developer` |
| Execution | Automatic, noninteractive, optimized for the available environment | Automatic CI runs and focused development reruns; optional pauses and live inspection during interactive development |
| Diagnostics | Concise output and useful failure artifacts; avoid unnecessary overhead | Richer logs, traces, screenshots, DOM snapshots and optional retained state |
| Async behavior | Use reliable, bounded synchronization required by the test | Add opt-in probes and diagnostics to inspect asynchronous work and readiness |
| Coverage | Preserve required full-stack collection and validity checks | Preserve equivalent coverage semantics; show diagnostic limitations explicitly |
| Share of Magento-backed CI test executions | 50% | 50% |

## Fast (CI) mode

- Run Magento in `production` mode and verify the effective runtime mode before starting tests.
- Minimize avoidable startup, instrumentation and artifact overhead, while retaining required tests, assertions, coverage and failure evidence.
- Support automatic execution, bounded resources and timeouts, clear exit codes and concise machine-readable results.
- Measure execution time and resource use against a documented baseline before and after optimizations. Do not trade correctness or coverage validity for speed.
- Capture enough evidence to diagnose a failure and make a focused Debug rerun possible.

## Debug mode for LLM-to-TDD

Debug mode is needed for the **LLM-to-TDD development loop**: write or refine a test with an LLM, run it and confirm that it fails for the intended reason, make the implementation change, rerun the test, and refactor while keeping the tests passing. Test outcomes, coverage and diagnostic evidence give the developer and LLM concrete feedback for each iteration. Coverage helps identify which code was exercised; assertions verify the expected behavior.

- Run Magento in `developer` mode and verify the effective runtime mode before starting tests.
- Support short, focused iterations on tests and implementation, with PHP, JavaScript, template and XML coverage available as feedback.
- Provide development helpers for inspecting asynchronous behavior: bounded probes for relevant requests, DOM/application state, and, where supported, background work such as queues. Report what was observed and why a wait timed out. Network idle alone is not proof that an operation completed correctly.
- Explore focused test reruns, live browser inspection, optional pauses, verbose application and runner logs, request diagnostics, screenshots, traces and HTML snapshots. Determine availability for each runner.
- Allow optional retention of the environment and artifacts for investigation, with explicit cleanup and protection against stale state affecting later runs.
- Investigate debugger integration separately, including whether PHP step debugging can coexist with coverage collectors. Document supported combinations and limitations rather than assuming compatibility.
- Bound diagnostic collection and avoid exposing credentials or sensitive data in logs and artifacts.

## CI coverage of both modes

- Split Magento-backed CI test executions evenly: **50% in Fast mode with Magento `production` mode, and 50% in Debug mode with Magento `developer` mode**. This applies to functional and E2E jobs that run Magento; checks that do not start Magento have no runtime mode to split.
- Keep the complete required test matrix and suites. Balance both modes across supported platforms, themes and runners so that neither Cypress nor Playwright, nor a particular platform or theme, is tested exclusively in one mode. If job workloads differ, balance the test executions rather than counting jobs alone.
- Include representative scenarios in both modes to catch regressions in production execution and in the LLM-to-TDD development workflow. Debug CI runs remain automatic, with interactive pauses disabled.
- Validate the same assertions and coverage rules in both modes. Review cross-matrix report comparisons for legitimate differences in execution paths between Magento runtime modes; equal coverage percentages are not a requirement, and differences must not hide missing or invalid collection.
- Record the selected MageLens mode and the verified Magento runtime mode in job names, logs and run metadata so failures and coverage results can be attributed to the correct configuration.

## Shared contract and configuration

The same selected tests, fixtures, assertions, coverage scope and success/failure semantics should apply in either mode unless a user explicitly changes a test option. Diagnostic timing can affect races; compare behavior and investigate differences rather than assuming identical execution. Both modes retain source preservation, run isolation, cleanup, and stale or incomplete coverage checks.

Define an explicit mode selector and document defaults, configuration precedence and per-run overrides. The selected MageLens mode determines the Magento runtime mode: Fast uses `production`, and Debug uses `developer`. Record both effective modes and relevant options in run metadata so results are reproducible. Preserve existing command behavior or provide a documented migration. Exact CLI syntax and defaults remain open design decisions.

## Delivery and validation

1. Inventory current execution, instrumentation and diagnostics for both runners; benchmark the existing baseline.
2. Define the mode contract, including Fast/production and Debug/developer mapping, configuration, compatibility and failure-artifact policy.
3. Implement Fast-mode optimizations and Debug helpers for the LLM-to-TDD loop incrementally, including asynchronous probes and cleanup.
4. Qualify both modes using representative functional and E2E scenarios with Cypress and Playwright. Compare outcomes and coverage for the same deterministic inputs; test failures, timeouts, interrupted runs and recovery.
5. Apply the 50/50 split to Magento-backed CI tests, balance platform/theme/runner coverage across modes, and validate mode-aware report comparisons.
6. Publish practical LLM-to-TDD examples and measured performance results, including known overhead and runner-specific limitations.

## Acceptance criteria

- [ ] Users can select and identify the effective mode, with documented defaults and overrides.
- [ ] Fast mode runs Magento in `production` mode and Debug mode runs Magento in `developer` mode; both are verified and recorded.
- [ ] Fast mode runs automatically and demonstrates measured performance improvements without weakening required validation or coverage.
- [ ] Debug mode supports a documented LLM-to-TDD loop: failing test, implementation change, passing test and refactoring, with coverage and diagnostic feedback.
- [ ] Debug mode provides documented asynchronous probes and useful diagnostic helpers with bounded waits and actionable failure output.
- [ ] Both modes support Cypress and Playwright and can be applied to functional and E2E workflows.
- [ ] Magento-backed CI test executions are split 50/50 between Fast/production and Debug/developer, with balanced platform, theme and runner coverage and no loss of required scenarios.
- [ ] Equivalent scenarios preserve test outcomes and coverage semantics across modes; differences and unsupported combinations are documented.
- [ ] Failures, interruptions, cleanup and reruns do not silently reuse stale data; retained state is explicit.
- [ ] Artifact handling, privacy, debugger compatibility and performance costs are documented.

## Related roadmap items

- [Roadmap](Roadmap)
- [Telemetry and performance auditing](Telemetry-and-Performance)
- [Coverage diagnostics for failed runs](Coverage-Diagnostics-for-Failed-Runs)
- [Branching](Branching)
