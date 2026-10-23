[← Roadmap](Roadmap)

**Status: planned.** Make slow runs explainable and performance regressions measurable, while distinguishing MageLens overhead from the behavior of the application under test.

## Current position and gap

MageLens records a run ID and start time, browser results, warm-up diagnostics, and PHP collection/cache metadata. The command already separates preparation, warm-up, collection and report generation, which provides useful measurement boundaries. See [run preparation](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/bin/prepare.cjs), [run orchestration](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/bin/run-coverage) and [PHP reporting](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/docker/php/report.php).

These artifacts are not yet a common stage-timing model or a persistent performance history. Preparation replaces the contents of `coverage/`, so historical measurements need a deliberately separate store. Existing warm-up diagnostics are useful for failures but should not be mistaken for a complete performance audit.

## Proposed scope

Start with local measurements of the MageLens workflow and a repeatable benchmark procedure. Add application request/page measurements as a separate, clearly labelled layer. Optional remote export can follow once the local schema and controls are useful; it is not required to benefit from telemetry.

| Measurement | Question it should answer |
| --- | --- |
| Stage duration and outcome | Was time spent preparing source, warming the application, executing tests, generating reports or cleaning up? |
| Test and request observations | Which scenarios or application operations account for slow execution? |
| Container CPU and memory | Is a resource limit or a particular service associated with the slowdown? |
| Collection/cache behavior | Did a cold discovery, instrumentation rebuild or cache miss explain the change? |
| Report size and generation time | Does the combined directory report remain practical as source scope grows? |

Record units, collection method and availability for each metric. Missing observations are unknown, not zero. Request timing is an end-to-end observation; it does not by itself identify a slow PHP function or SQL query.

## Proposed implementation

1. Add a versioned local event/summary format correlated with the coverage run ID. Record stage start/end, duration, outcome and relevant configuration. Use monotonic clocks for durations and wall-clock timestamps for ordering.
2. Capture setup and failure paths as well as successful runs. Preserve useful events if warm-up, collection, rendering or cleanup fails. Performance-data errors must be visible without rewriting the coverage result.
3. Store bounded history outside the directory cleared by coverage preparation. Provide retention and explicit export controls, with links back to the corresponding report when retained.
4. Add comparable benchmark baselines and a report showing stage changes, repeated-run variation and configured regression budgets.
5. Add optional application observations and resource sampling after measuring their own overhead. Keep any later profiler or remote exporter an explicit extension.

Use an allowlist for telemetry fields. By default, keep data local and omit credentials, request bodies, query strings, customer information and raw environment values. Describe precisely what an optional export includes. These boundaries are part of the feature design, not a reason to block ordinary local measurements.

## Performance audit method

Separate first installation, cold coverage preparation and repeated warm runs. Record the tested commit, dependency versions, source scope, platform/theme/runner, host architecture, Docker resources and any emulation. Compare repeated runs under equivalent conditions and publish the sample count and variation; a single slow run is not enough evidence of a regression.

Measure telemetry-on versus telemetry-off overhead first. To estimate coverage instrumentation overhead, design a separate benchmark path with equivalent application behavior and fixtures; the ordinary coverage command is not an uninstrumented baseline. Do not infer production throughput from a local developer-mode E2E environment.

Set timing and memory budgets only after establishing baselines. Start regression reporting in advisory mode, investigate noise, and gate releases only on agreed reproducible budgets. Keep failed functional or coverage-integrity checks independently failing.

## Acceptance criteria

- Every measured run has correlated stage durations and outcomes, including interrupted and failed stages where capture is possible.
- History survives the next coverage run and follows a documented retention limit.
- A developer can identify the stage responsible for a slowdown and see the environment and baseline used for comparison.
- Repeated benchmarks distinguish cold/warm behavior and report measurement variation and telemetry overhead.
- Missing data, incompatible baselines and unsupported measurements are explicit; no fabricated zero values or unexplained performance scores appear.
- Both browser runners produce equivalent core telemetry fields, and redaction/export controls are tested.

## Decisions and dependencies

Agree on the first metrics, retention policy and benchmark hosts before selecting regression thresholds or an export backend. Windows and macOS investigations should contribute baselines early. Share run identity and navigation with [the combined report](Unified-Reports) and [IDE integration](IDE-Integration), while keeping timing results separate from coverage percentages.
