[← Roadmap](Roadmap)

**🟢 Available in [v1.11.1](https://github.com/MageLens/MageLens/releases/tag/v1.11.1).** Open `coverage/index.html` or a [live demo report](https://magelens.github.io/MageLens/). Switch views at the top of the report to answer a different question about the same run.

| Question | View | What to look for |
| --- | --- | --- |
| Which parts of this module did we exercise? | [By directory](Unified-Reports) | Browse PHP, JavaScript, templates and XML together. Open a file to see its original source. |
| Which code did this journey reach? | [By test](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) | Pick a browser or CLI attempt. Retries are separate. Shared activity has its own view. |
| What did a particular collector measure? | By language | Browse a collector’s tree, then follow its native report link for statements, functions, branches or XML declaration details. |

Search within the current directory, sort rows, or use the home icon to return to the overview. Source highlighting and navigation work offline when the report bundle stays together. Keep the full coverage directory private. To share the standalone summary, run `./bin/export-coverage` and send `coverage/share.html`.

## How the views fit together

MageLens uses [Core’s shared coverage renderer](https://github.com/MageLens/Core/tree/v0.3.0/shared-coverage) for common navigation, tables and source views. Each collector retains its own measurement units and limitations. A missing measurement is different from an eligible line with zero hits.

[Report guide](https://github.com/MageLens/MageLens/blob/v1.11.1/compose/docs/coverage.md#coverage-report-views) · [SQLite queries](Machine-readable-reports) · [View switcher](https://github.com/MageLens/MageLens/issues/100) · [Shared renderer](https://github.com/MageLens/Core/issues/1)