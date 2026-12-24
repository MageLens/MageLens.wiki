<!-- Copyright (c)  MageLens -->

[← Roadmap](Roadmap)

**🟡 Local measurements are available in [v1.12.1](https://github.com/MageLens/MageLens/releases/tag/v1.12.1).** Historical comparisons, regression budgets and application profiling remain planned.

## Measure a coverage run

Run these commands from the installation directory (`compose/` in a checkout).

```bash
./bin/run-coverage --include-machine-report --measure
sqlite3 -readonly coverage/report.sqlite
```

`--measure` requires `--include-machine-report`. In SQLite, check where the run spent its time.

```sql
SELECT stage, outcome, ROUND(duration_ms / 1000.0, 1) AS seconds
FROM measurement_stages
ORDER BY sequence;
```

The `run` row spans the stages and cleanup. Avoid adding it to the individual durations. Use `measurement_environment` to check the platform, theme, runner, resources and dependency pins. Check `measurement_sizes` for raw and total coverage bytes. Unavailable values are `NULL`.

For comparable results, keep the same [installation mode](CI-and-Debug-Modes). Fast compresses PHP records by default and Debug keeps them raw. Check `mode` and `records` in `coverage/run.json` before comparing sizes or durations.

Once the measurement writer starts, recorded observations can survive a later failure or interruption. An early failure may leave no database. Copy the file elsewhere before the next run replaces the local coverage output.

[Measurement reference](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#run-measurements) · [Stage measurements](https://github.com/MageLens/MageLens/issues/96)

## Proposed follow-ups

Retain comparable runs outside `coverage/` with explicit retention and export controls. Use the local measurements as a baseline for repeatable benchmarks. Request timings, resource sampling and remote export need separate design and overhead checks.

| Measurement | Question it should answer |
| --- | --- |
| Stage duration and outcome | Was time spent preparing source, warming the application, executing tests, generating reports or cleaning up? |
| Test and request observations | Which scenarios or application operations account for slow execution? |
| Container CPU and memory | Is a resource limit or a particular service associated with the slowdown? |
| Collection/cache behavior | Did a cold discovery, instrumentation rebuild or cache miss explain the change? |
| Report size and generation time | Does the combined directory report remain practical as source scope grows? |

Record units, collection method and availability for each metric. Missing observations are unknown, not zero. Request timing is an end-to-end observation; it does not by itself identify a slow PHP function or SQL query.

Use an allowlist for telemetry fields. By default, keep data local and omit credentials, request bodies, query strings, customer information and raw environment values. Describe precisely what an optional export includes. These boundaries are part of the feature design, not a reason to block ordinary local measurements.

## Performance audit method

Separate first installation, cold coverage preparation and repeated warm runs. Record the tested commit, dependency versions, source scope, platform/theme/runner, host architecture, Docker resources and any emulation. Compare repeated runs under equivalent conditions and publish the sample count and variation; a single slow run is not enough evidence of a regression.

Measure telemetry-on versus telemetry-off overhead first. To estimate coverage instrumentation overhead, design a separate benchmark path with equivalent application behavior and fixtures; the ordinary coverage command is not an uninstrumented baseline. Do not infer production throughput from a local developer-mode E2E environment.

Set timing and memory budgets only after establishing baselines. Start regression reporting in advisory mode, investigate noise, and gate releases only on agreed reproducible budgets. Keep failed functional or coverage-integrity checks independently failing.

## Acceptance criteria for performance history

- Every measured run has correlated stage durations and outcomes, including interrupted and failed stages where capture is possible.
- History survives the next coverage run and follows a documented retention limit.
- A developer can identify the stage responsible for a slowdown and see the environment and baseline used for comparison.
- Repeated benchmarks distinguish cold/warm behavior and report measurement variation and telemetry overhead.
- Missing data, incompatible baselines and unsupported measurements are explicit; no fabricated zero values or unexplained performance scores appear.
- Both browser runners produce equivalent core telemetry fields, and redaction/export controls are tested.

## Decisions and dependencies

Agree on the retention policy and benchmark hosts before selecting regression thresholds or an export backend. Windows and macOS investigations should contribute baselines early. Share run identity and navigation with [the combined report](Unified-Reports) and [IDE integration](IDE-Integration), while keeping timing results separate from coverage percentages.