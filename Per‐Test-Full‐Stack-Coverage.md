[← Roadmap](Roadmap)

**Status:** Per-attempt collection implemented. Published navigation and SQLite queries are planned.

**Priority:** High  
**Initiative:** OSS-01

## Motivation

Aggregate coverage shows what the suite executed, but not which scenarios produced that evidence. Developers and external AI agents need to navigate from source code to relevant tests and from a test to the code it exercised.

When the Cypress, Playwright or CLI tests finish, their attempt IDs tie covered PHP lines, JavaScript and template counters, and XML declarations to the tests that exercised them. The run writes private data to `coverage/attribution/`, including separate retry attempts and explicitly unattributed work. The HTML demo and published report exclude these files. [Per-test attribution guide](https://github.com/MageLens/MageLens/blob/HEAD/docs/coverage.md#per-test-attribution)

## Goals

- Associate individual tests with PHP, JavaScript, template and XML evidence.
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

Coordinate collection contracts with the SQLite schema, [failed-run diagnostics](Coverage-Diagnostics-for-Failed-Runs) and [validated shard merging](Parallel-Coverage-Collection-and-Merging). [Change-aware coverage](https://github.com/MageLens/MageLens/wiki/Change%E2%80%90Aware-Coverage) consumes observed test-to-code relationships. [XML](XML-Configuration-Coverage) hits inherit the attempt of the collected request or CLI command. Planned [EAV](EAV-Attribute-Usage-Coverage) usage should retain test and attempt identity where supported; [background work](CLI-and-Background-Process-Coverage) requires reliable job or message correlation.

## Nuances

Do not infer ownership from the final aggregate report or subtract cumulative boolean hit sets to determine what each test executed. Storing aggregate coverage in SQLite does not create attribution. Coverage proves execution, not that an assertion checked the result.

Factual test-to-code lookups, including queries over retained evidence, remain available in OSS.
