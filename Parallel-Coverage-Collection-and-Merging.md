[← Roadmap](Roadmap)

**Status:** Planned  
**Priority:** Medium  
**Initiative:** OSS-05

## Motivation

Large suites need independently executed shards while retaining one trustworthy view of their combined evidence.

## Goals

- Provide supported collection and merge interfaces for independent shards.
- Combine compatible PHP, JavaScript and template execution records.
- Keep user-directed sharding compatible with existing CI systems.

## Acceptance criteria

- Validate source revision, source hashes, instrumentation identity and compatible runtime/scope metadata.
- Require an explicit expected shard and test inventory.
- Detect missing, duplicate, incompatible and incomplete contributions.
- Preserve original run, shard, test, attempt and retry provenance.
- Merge compatible execution points and counters before calculating percentages.
- Retain eligible unvisited files and measurement warnings, keeping collector semantics distinct.
- Permit diagnostic partial results without claiming complete success; successful publication still requires the expected inventory, successful tests and complete valid evidence.

## Dependencies and related work

Use the [SQLite report's versioned evidence contracts](Machine-readable-reports), [per-test attribution](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) and [failed-run diagnostic states](Coverage-Diagnostics-for-Failed-Runs). Finalize a portable database after collection and validated merging; independent shards must not write concurrently into one report database.

[One combined report by directory](Unified-Reports) remains a presentation initiative. This page specifies merging compatible independently collected evidence, not blending directory displays or arbitrary historical runs.

## Nuances

Do not add or average coverage percentages, or merge incompatible runs by rewriting their identities. Declare compatibility and expected contributions before interpreting a combined result.

Collection formats, user-directed sharding and validated merging remain OSS. Automatic workload balancing, worker allocation, managed environments and resource optimization belong to MageLens Commerce, whose integration needs its own validation.
