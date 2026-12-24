<!-- Copyright (c)  MageLens -->

[← Roadmap](Roadmap)

**🟢 SQLite export is available in [v1.12.1](https://github.com/MageLens/MageLens/releases/tag/v1.12.1).** Query coverage by file, module, test or attempt without parsing HTML. Run these commands from the installation directory (`compose/` in a Git checkout).

```bash
./bin/run-coverage --include-machine-report
sqlite3 -readonly coverage/report.sqlite
```

The flag adds `coverage/report.sqlite` and `coverage/schema.sql` alongside the existing reports. Both files are served at the installation’s report URL. Without the flag, MageLens skips this export.

## Check the evidence first

```sql
SELECT schema_version, collector, status, scope, limitations
FROM manifest
ORDER BY collector;
```

The manifest records the run ID, source commit when available and measurement limitations. Read the status before interpreting a zero.

| Status | How to read the result |
| --- | --- |
| `collected` | Eligible units without hits are uncovered. |
| `inventory_only` | The template inventory exists, but no observations arrived. Execution and DOM presence show **N/A**. |
| `not_collected` | No verified records are available for this collector. Check [failed-run diagnostics](Coverage-Diagnostics-for-Failed-Runs). |
| `in_progress` | Measurements have started. The run may still be active or may have stopped before finalization. |

**Schema v2** keeps inventory-only units in `records` with `covered IS NULL` in `record_coverage`. They never enter `uncovered_records`. The totals views report zero measured units and a `NULL` percentage for that inventory. Filter on `total > 0` when ranking files. For older schema v1 databases, first restrict queries to collectors with `manifest.status = 'collected'`.

## Find files with missed PHP lines

```sql
SELECT file_path, covered, total, percent
FROM file_totals
WHERE source_type = 'php' AND metric = 'lines' AND total > 0 AND covered < total
ORDER BY percent, file_path
LIMIT 20;
```

Use `module_totals` or `metric_totals` for broader summaries, `uncovered_records` for individual eligible points, and [`record_attempts`](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) for test-to-code lookups. Each metric retains its own units. For example, PHP records line execution while JavaScript has separate statement, function and branch counters. The exporter checks totals against the collector reports before publication.

Add [`--measure`](Telemetry-and-Performance) to capture run stages, environment and sizes in the same database.

[Database guide and example queries](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#coverage-database) · [Versioned schema](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/bin/report-schema.sql) · [Implementation](https://github.com/MageLens/MageLens/pull/86)

## Remaining work

[Change-aware coverage](https://github.com/MageLens/MageLens/issues/95) would match a Git diff to the measured source revision and show the tests that touched eligible changes. A dedicated query CLI with pagination and explicit truncation, MCP integration and cross-run comparisons remain proposals. Ordinary read-only SQL works today.

### Related proposals

- [Failed-run diagnostics](Coverage-Diagnostics-for-Failed-Runs) separates test outcomes from collector completeness.
- [Background collection](CLI-and-Background-Process-Coverage), [validated shard merging](Parallel-Coverage-Collection-and-Merging) and [PHP branch coverage](Advanced-PHP-Branch-Coverage) need compatible identities, scope and collector capabilities.
- [XML configuration](XML-Configuration-Coverage) and [EAV usage](EAV-Attribute-Usage-Coverage) describe different observations. Keep each tied to its source and attempt wherever supported.