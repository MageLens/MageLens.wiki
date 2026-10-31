[← Roadmap](Roadmap)

**Status:** Planned  
**Priority:** High  
**Initiative:** OSS-01

## Motivation

Aggregate coverage shows what the suite executed, but not which scenarios produced that evidence. Developers and external AI agents need to navigate from source code to relevant tests and from a test to the code it exercised.

## Goals

- Associate individual E2E tests with PHP, JavaScript and template execution.
- Preserve stable test identities, parameterization, runner information and separate retry attempts.
- Correlate HTTP requests and browser contexts with their originating test attempts.
- Expose these relationships through the [SQLite report and deterministic queries](Machine-readable-reports).

## Acceptance criteria

- Query tests that executed a file or eligible coverage point, and code executed by a specific test attempt.
- Record both tests when two tests execute the same point; supported parallel execution must not mix attribution.
- Keep late-finishing requests attached to their originating attempt.
- Distinguish failed attempts from successful retries.
- Explicitly identify shared setup, warm-up, unattributed execution and missing evidence.
- Preserve collector-specific measurement semantics and source/run identity for every attributed observation.

## Dependencies and related work

Coordinate collection contracts with the SQLite schema, [failed-run diagnostics](Coverage-Diagnostics-for-Failed-Runs) and [validated shard merging](Parallel-Coverage-Collection-and-Merging). [Change-aware coverage](https://github.com/MageLens/MageLens/wiki/Change%E2%80%90Aware-Coverage) consumes observed test-to-code relationships. Future [XML](XML-Configuration-Coverage) and [EAV](EAV-Attribute-Usage-Coverage) usage should retain test and attempt identity wherever their collectors support it; [background work](CLI-and-Background-Process-Coverage) requires reliable job or message correlation.

## Nuances

Do not infer ownership from the final aggregate report or subtract cumulative boolean hit sets to determine what each test executed. Storing aggregate coverage in SQLite does not create attribution. Coverage proves execution, not that an assertion checked the result.

Factual test-to-code lookups remain OSS, including queries over retained evidence. Historical, risk-aware selection policy and managed execution belong to MageLens Commerce; ordinary evidence access does not require Commerce.
