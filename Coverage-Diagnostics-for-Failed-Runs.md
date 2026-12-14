[← Roadmap](Roadmap) · OSS-03

**🟡 [v1.11.1](https://github.com/MageLens/MageLens/releases/tag/v1.11.1) publishes validated coverage after test failures.** A wider diagnostic export for incomplete collection remains a proposal.

## What to expect

| Outcome | What to inspect |
| --- | --- |
| A browser or CLI test fails and report validation passes | Open `coverage/index.html` for failed tests and coverage. The runner badge shows failure. `./bin/run-coverage` exits with an error after publication. |
| A browser test fails | The CLI suite still runs. Inspect the failed attempt in **By test** and check its screenshot and HTML snapshot. |
| A suite aborts without a recorded test failure, or the run is interrupted | No new report is published. An interruption stops the active suite. [Measurements](Telemetry-and-Performance) already recorded may still be available locally. |
| Report validation fails | MageLens withholds publication. Review the failing check before relying on any local files. |

`coverage/summary.json` records suite outcomes under `tests`. Skipped and pending tests do not count as executed. Cypress stores HTML beside the screenshot under `cypress/screenshots/`. Playwright keeps it in the attempt folder under `coverage/playwright-artifacts/`. These files can contain store data. Keep them private.

[Run lifecycle](https://github.com/MageLens/MageLens/blob/v1.11.1/compose/docs/coverage.md#run-lifecycle) · [Test attempts](https://github.com/MageLens/MageLens/blob/v1.11.1/compose/docs/coverage.md#test-attempts) · [Issue #97](https://github.com/MageLens/MageLens/issues/97)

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