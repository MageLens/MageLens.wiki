<!-- Copyright (c)  MageLens -->

[← Roadmap](Roadmap)

**🟢 Available in [v1.12.1](https://github.com/MageLens/MageLens/releases/tag/v1.12.1).** Open `coverage/index.html` or a [live demo report](https://magelens.github.io/MageLens/). Switch views at the top of the report to answer a different question about the same run.

| Question | View | What to look for |
| --- | --- | --- |
| Which parts of this module did we exercise? | [By directory](Unified-Reports) | Browse PHP, JavaScript, templates and XML together. Open a file to see its original source. |
| Which code did this journey reach? | [By test](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) | Pick a browser or CLI attempt. Retries are separate. Shared activity has its own view. |
| What did a particular collector measure? | By language | Browse a collector’s tree, then follow its native report link for statements, functions, branches or XML declaration details. |

Search within the current directory, sort rows, or use the home icon to return to the overview. Source highlighting and navigation work offline when the report bundle stays together. Keep the full coverage directory private. To share the standalone summary, run `./bin/export-coverage` and send `coverage/share.html`.

## Inspect the customer menu

In the Hyvä CSP demo, open **By language → Templates** in the [Cypress](https://magelens.github.io/MageLens/hyva-cypress/combined/language-template.html) or [Playwright](https://magelens.github.io/MageLens/hyva-playwright/combined/language-template.html) report. Search for `customer-menu.phtml` and open the file. On a published article, the reader opens and closes **My Account**. Look for hits on `@click="toggleOpen"` and `x-show="open"`. Both runners covered **5/5 measured template lines** in the v1.12.1 demo.

The demo uses an unchanged copy of the Hyvä menu under `app/code/MageOS/BlogHyva/view/frontend/templates/header/`. That puts the menu in the normal application scope. A [directory](Unified-Reports) hit on a PHTML line can come from PHP alone. The Templates view shows which bindings actually ran.

## How the views fit together

MageLens uses [Core’s shared coverage renderer](https://github.com/MageLens/Core/tree/v0.4.0/shared-coverage) for common navigation, tables and source views. Each collector retains its own measurement units and limitations.

If no template observations arrive, execution and DOM presence both show **N/A**. Check `metrics.templates.status` in `coverage/summary.json`. With `inventory_only`, [SQLite](Machine-readable-reports#check-the-evidence-first) retains source locations, and PHP in the same file can still count. With `collected`, eligible units with zero hits count as uncovered.

[Report guide](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#coverage-report-views) · [SQLite queries](Machine-readable-reports) · [View switcher](https://github.com/MageLens/MageLens/issues/100) · [Shared renderer](https://github.com/MageLens/Core/issues/1)