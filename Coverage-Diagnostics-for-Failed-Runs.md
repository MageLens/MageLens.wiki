[← Roadmap](Roadmap)

**Status:** Planned  
**Priority:** High  
**Initiative:** OSS-03

## Motivation

Coverage evidence is especially useful during debugging when a test fails or collection is interrupted. Useful observations should remain inspectable without being mistaken for a successful full-suite report.

## Goals

- Preserve queryable observations from failed and incomplete runs.
- Associate available evidence with tests, attempts, requests and failure diagnostics.
- Keep functional test outcomes independent from collection completeness.

## Acceptance criteria

- Export available diagnostics when reporting remains technically possible after failure or interruption.
- Distinguish functional test failures from collector failures.
- Label evidence as complete, partial, invalid or unavailable, preserving missing-evidence explanations and attempt identity.
- Retain available observations with source/run identity and measurement limitations; do not turn missing evidence into zero hits.
- Never present partial observations as a successful full-suite result.
- Keep successful badges and report-publication gates subject to their existing test, completeness, source-integrity and run-identity rules.
- Preserve fixture, instrumentation and collection cleanup after failures and interruptions.

## Dependencies and related work

Use the [SQLite report](Machine-readable-reports) for diagnostic export and bounded queries, with [per-test attribution](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) where supported. Coordinate failure events with [telemetry](Telemetry-and-Performance), [background collection](CLI-and-Background-Process-Coverage) and [shard merging](Parallel-Coverage-Collection-and-Merging). Diagnostic export is separate from publishing successful coverage; existing [combined-report](Unified-Reports) and [IDE](IDE-Integration) success gates remain intact.

## Nuances

A failed test does not automatically invalidate every observation collected before failure. A passing test does not prove that every collector completed. A process or storage failure may prevent recovery; report that limitation instead of promising an artifact in every failure mode.

Failed-run evidence collection, export and deterministic inspection remain OSS. MageLens Commerce may add managed investigation workflows around this evidence.
