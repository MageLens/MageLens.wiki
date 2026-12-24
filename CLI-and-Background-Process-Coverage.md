<!-- Copyright (c)  MageLens -->

[← Roadmap](Roadmap)

**Status:** Explicit CLI test collection implemented. Wider background worker coverage is planned.

**Priority:** High  
**Initiative:** OSS-04

## Motivation

Important Magento behavior occurs outside HTTP requests, including queue consumers, scheduled jobs, indexing and explicit CLI operations.

Explicit CLI tests already run Magento CLI and n98-magerun2 commands with run and attempt attribution. The [XML report](XML-Configuration-Coverage) distinguishes cron schedule evaluation, handler entry and completion. A direct MageRun call can exercise a handler. To cover a `<config_path>` schedule, Magento must resolve and evaluate its expression. See the [CLI test guide](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#cli-tests) for commands and fixtures.

## Goals

- Extend PHP collection to controlled CLI commands, cron jobs, queue consumers and indexers.
- Associate executed work with originating scenarios when reliable correlation is available.
- Expose process identity, collection boundaries and completeness.

## Acceptance criteria

- Support explicitly invoked, bounded non-HTTP execution in isolated test environments.
- Distinguish scheduled or enqueued work from work actually executed.
- Preserve originating run and attempt identities where supported; correlate individual jobs or messages rather than attributing all activity in a shared worker to a browser test.
- Label unsupported or unattributed asynchronous execution and explain missing evidence.
- Handle process shutdown, timeouts, interruptions and cleanup.
- Prevent unrelated background work from contaminating a scenario's evidence.
- Keep setup and warm-up separate from measured scenarios unless explicitly included in the declared collection scope.

## Dependencies and related work

This is the shared PHP/process collection work supporting the existing [XML configuration proposal's setup and background collection](XML-Configuration-Coverage#proposed-delivery). Preserve that proposal's family-specific distinctions, including interpreted, planned and applied schema work; do not create a competing lifecycle specification.

Use [per-test attribution](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage), [SQLite reporting](Machine-readable-reports) and [failed-run diagnostics](Coverage-Diagnostics-for-Failed-Runs) for correlation and completeness. [EAV usage](EAV-Attribute-Usage-Coverage) may consume the same process context where its collectors support it.

## Nuances

Enqueueing a message or scheduling a job does not prove its handler ran. Unsupported propagation must remain unattributed rather than guessed. Background collection may move earlier in the dependency sequence for projects whose critical behavior is asynchronous.

HTTP, CLI and background execution evidence remain available in OSS.
