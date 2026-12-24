<!-- Copyright (c)  MageLens -->

[← Roadmap](Roadmap) · OSS-03

**🟡 [v1.12.1](https://github.com/MageLens/MageLens/releases/tag/v1.12.1) publishes validated coverage after test failures.** Configuration drift can leave independently validated reports available locally. Broader diagnostics for incomplete collection remain proposed.

## What to expect

| Outcome | What to inspect |
| --- | --- |
| A browser or CLI test fails and report validation passes | Open `coverage/index.html` for failed tests and coverage. The runner badge shows failure. `./bin/run-coverage` exits with an error after publication. |
| A browser test fails | The CLI suite still runs. Inspect the failed attempt in **By test** and check its screenshot and HTML snapshot. |
| A suite aborts without a recorded test failure, or the run is interrupted | No new report is published. An interruption stops the active suite. [Measurements](Telemetry-and-Performance) already recorded may still be available locally. |
| PHP or XML validation detects a configuration change | The command exits non-zero. No combined report or badges are published. Inspect the reported component, scope or path and the verified local reports. |

`coverage/summary.json` records suite outcomes under `tests`. Skipped and pending tests do not count as executed. Cypress stores HTML beside the screenshot under `cypress/screenshots/`. Playwright keeps it in the attempt folder under `coverage/playwright-artifacts/`. These files can contain store data. Keep them private.

[Run lifecycle](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#run-lifecycle) · [Test attempts](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#test-attempts) · [Issue #97](https://github.com/MageLens/MageLens/issues/97)

## When tests change configuration

Restore tracked settings **before the suite ends**. Project cleanup runs after validation. If a database override existed, restore its original value at the same scope and path. A new row ID or timestamp is fine. If the test created the override, remove just that override. Writing the XML default into the database still leaves an override.

A configuration read served by an override earns no XML credit, even after restoration. For deployment file changes and theme selection, follow the [configuration test guide](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#tests-that-change-configuration). Tests that intentionally leave a changed database setting are [a follow-up](https://github.com/MageLens/MageLens/issues/237).

On a validation failure, check the named scope or path. MageLens omits configuration values and redacts sensitive identifiers. Save the private evidence in `coverage/` before rerunning. For example, PHP results can survive an XML-only failure. If a recheck rejects a report, MageLens removes its export and stale SQLite results. In the [optional database](Machine-readable-reports), check `manifest.status` for `not_collected`. Recorded [measurements](Telemetry-and-Performance) are preserved.

## Proposed extensions

- Preserve queryable observations from failed and incomplete runs.
- Associate available evidence with tests, attempts, requests and failure diagnostics.
- Keep functional test outcomes independent from collection completeness.

## Acceptance criteria for partial diagnostics

- Export available diagnostics when reporting remains technically possible after failure or interruption.
- Distinguish functional test failures from collector failures.
- Label evidence as complete, partial, invalid or unavailable, preserving missing-evidence explanations and attempt identity.
- Retain available observations with source/run identity and measurement limitations; do not turn missing evidence into zero hits.
- Never present partial observations as a successful full-suite result.
- Keep successful badges and report-publication gates subject to their existing outcome, completeness, source-integrity and run-identity rules.
- Preserve fixture, instrumentation and collection cleanup after failures and interruptions.

## Dependencies and related work

Use the [SQLite report](Machine-readable-reports) for diagnostic export and bounded queries, with [per-test attribution](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) where supported. Coordinate failure events with [telemetry](Telemetry-and-Performance), [background collection](CLI-and-Background-Process-Coverage) and [shard merging](Parallel-Coverage-Collection-and-Merging). Diagnostic export is separate from publishing successful coverage; existing [combined-report](Unified-Reports) and [IDE](IDE-Integration) success gates remain intact.

## Nuances

A failed test does not automatically invalidate every observation collected before failure. A passing test does not prove that every collector completed. A process or storage failure may prevent recovery; report that limitation instead of promising an artifact in every failure mode.

Failed-run evidence collection, export and deterministic inspection remain available in OSS.