<!-- Copyright (c)  MageLens -->

[← Roadmap](Roadmap) · [All report views](Unified-Report)

**🟢 Available in [v1.12.1](https://github.com/MageLens/MageLens/releases/tag/v1.12.1).** The **By directory** view puts PHP, JavaScript, HTML/PHTML and XML coverage in one tree. Use it to review a whole feature without switching between collector reports.

## Review a module

1. Open a [live demo report](https://magelens.github.io/MageLens/) or your local `coverage/index.html` and choose **By directory**.
2. Search beneath the current directory for a module or file. Sort the results and open a directory to narrow the scope. Chains of folders with a single child collapse into one link.
3. Open an original source file to inspect covered and missed lines. Check measurement limitations before treating a gap as missing test coverage.
4. Switch to [By test](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) to inspect an individual journey, or **By language** to explore the native collector metrics.

## How totals work

A measured source line counts **once** in the combined directory view. Any observed hit on that line covers it. For example, a PHTML line with both PHP and an inline script can appear covered because PHP executed. Check the script counters before concluding that its JavaScript ran.

Directory totals roll up the underlying measured lines. A large file contributes more lines than a small one. Averaging file percentages would give both files equal weight. Unmeasured code stays outside the denominator, and DOM presence alone does not establish that a template expression ran.

The [SQLite report](Machine-readable-reports) exposes the individual metrics for queries. Keep PHP lines, JavaScript statements and branches, template expressions and XML runtime effects separate when comparing those metrics. Adding the collector totals can double-count mixed source lines.

[Measurement rules](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#coverage-report-views) · [Directory aggregation](https://github.com/MageLens/Core/tree/v0.4.0/shared-coverage) · [Original proposal and revision history](https://github.com/MageLens/MageLens/wiki/Unified-Reports/_history)