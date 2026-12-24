<!-- Copyright (c)  MageLens -->

[← Roadmap](Roadmap) · OSS-01

**🟢 Available in [v1.12.1](https://github.com/MageLens/MageLens/releases/tag/v1.12.1).** Open `coverage/index.html`, choose **By test** and select a Cypress, Playwright or CLI attempt. Each retry has its own outcome and highlighted source. Use the shared activity view to inspect execution outside an individual attempt.

## Which tests ran this file?

Run `./bin/run-coverage --include-machine-report` and open [the SQLite report](Machine-readable-reports). Replace the example path with a file relative to the Magento root.

```sql
SELECT DISTINCT runner, spec, test_name, retry, outcome, attempt_key
FROM record_attempts
WHERE file_path = 'app/code/MageOS/Blog/Controller/Post/View.php'
ORDER BY runner, spec, test_name, retry, attempt_key
LIMIT 25;
```

Use an `attempt_key` from the results to see what that attempt reached.

```sql
SELECT DISTINCT file_path, source_type, metric, start_line, end_line
FROM record_attempts
WHERE attempt_key = 'replace-with-attempt-key'
ORDER BY file_path, start_line, end_line, source_type, metric
LIMIT 100;
```

## Measurement boundaries

- Collected requests and commands link PHP lines and observed XML effects to the originating attempt. JavaScript and template attribution uses statement, function and branch counters. Template executable-line totals and DOM presence do not carry per-attempt attribution.
- Failed attempts can earn coverage. Skipped and pending attempts receive no credit. For JavaScript totals use `coverage/js/coverage-final.json`. The raw Cypress counters can still include skipped or pending attempts.
- Several tests can reach the same point. Shared work remains separate in `unattributed_hits`. A hit shows that code ran. Only the test’s assertions tell you what it checked.
- The raw JSON in `coverage/attribution/` stays local. The HTML report shows the derived views. The optional SQLite export includes names, spec paths, retries, outcomes and attributed records. Check the `test-attribution` row in `manifest` before drawing conclusions.

[Attribution guide](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#per-test-attribution) · [Change-aware coverage](https://github.com/MageLens/MageLens/issues/95) · [Failed runs](Coverage-Diagnostics-for-Failed-Runs) · [Background work](CLI-and-Background-Process-Coverage) · [Shard merging](Parallel-Coverage-Collection-and-Merging)