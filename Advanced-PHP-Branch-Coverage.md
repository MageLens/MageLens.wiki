[← Roadmap](Roadmap)

**Status:** Planned  
**Priority:** Medium  
**Initiative:** OSS-06

## Motivation

Line coverage can leave decision outcomes untested even when every relevant line executes. Critical business logic needs an optional deeper measurement.

## Goals

- Offer PHP branch-level measurement for selected scenarios or modules.
- Identify unexecuted decision outcomes.
- Keep lightweight line coverage as the default workflow.

## Acceptance criteria

- Declare supported collectors, versions and measurement capabilities before enabling collection.
- Report branches separately from lines, with their own eligible units and limitations.
- Preserve original source mapping and explicitly identify unsupported cases.
- Support selective collection with a declared scope to control overhead.
- Measure collection overhead before making performance claims.
- Never imply branch coverage is available from a collector that only supplies line coverage.

## Dependencies and related work

Extend the [SQLite report](Machine-readable-reports) with versioned capability and branch evidence contracts, coordinating optional [test/attempt attribution](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage), [change-aware queries](https://github.com/MageLens/MageLens/wiki/Change%E2%80%90Aware-Coverage) and [validated merging](Parallel-Coverage-Collection-and-Merging). Use the [telemetry and performance method](Telemetry-and-Performance) to qualify overhead; collector choice and supported versions remain implementation decisions.

## Nuances

Branch coverage and mutation testing answer different questions: observing a decision outcome does not establish that assertions would detect a realistic fault. No branch collector, speed target or delivery date is promised by this proposal.

Optional PHP branch collection belongs in OSS. Targeted mutation testing workflows belong to MageLens Commerce; raw branch evidence and ordinary queries remain available to developers and external agents.
