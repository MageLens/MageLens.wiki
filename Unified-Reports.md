[← Roadmap](Roadmap)

**Status: planned.** Replace the four separate detailed coverage reports with **one combined report organized by source directory**. PHP, JavaScript, template and XML results must appear together at each level of the same tree.

## Current position and gap

Today `coverage/index.html` displays a summary and sends the reader to `coverage/php/`, `coverage/js/`, `coverage/templates/` or `coverage/xml/` to inspect directories and files. That is an overview of four reports, not a combined directory report. See the [current overview generator](https://github.com/MageLens/MageLens/blob/HEAD/bin/report-index.cjs).

The missing capability is to answer “How well is this module or directory covered?” in one place, without locating the same directory in four different report interfaces. Merging historical runs is outside this initiative.

## Intended experience

Open one report and browse a shared source tree, for example `app/code/Application/Blog/`. Each directory row contains all four coverage dimensions, calculated from its eligible descendants. Expanding or opening a row reveals child directories and files within the same interface. Breadcrumbs, search and sorting continue to operate on that shared hierarchy.

Illustrative layout only; these are not measured results:

| Directory or file | PHP lines | JavaScript statements | Template executable lines | XML measured lines |
| --- | --- | --- | --- | --- |
| `app/code/Application/Blog/` | covered / eligible · % | covered / eligible · % | covered / eligible · % | covered / eligible · % |
| ↳ `Controller/` | covered / eligible · % | — | — | — |
| ↳ `view/frontend/` | covered / eligible · % | covered / eligible · % | covered / eligible · % | covered / eligible · % |
| ↳ ↳ `templates/blog.phtml` | covered / eligible · % | — | covered / eligible · % | — |
| ↳ ↳ `layout/blog_index_index.xml` | — | — | — | covered / eligible · % |

XML percentages exclude unmeasured declarations and count each measured line once, with coverage when any declaration on it has an observed effect. The example `.phtml` file appears once, with both its PHP and template measurements. Inline JavaScript remains part of template coverage, following the existing collector semantics. A whole `.js` file contributes to the JavaScript column. `—` means there are no eligible units for that dimension; `0%` means eligible units exist but none executed.

## Aggregation rules

- Normalize collector paths to one source-relative identity. Never merge unrelated files merely because their basenames match.
- For each directory and measurement type, sum covered units and eligible units across descendant files, then calculate the percentage. Do not average child percentages or count a directory subtotal again alongside its files.
- Preserve zero-hit eligible files, active-theme scope and explicit vendor selections. Keep unsupported template syntax and exclusions discoverable from the affected directory.
- Keep the four metrics side by side. PHP lines, JavaScript statements, template executable lines and measured XML lines have different denominators; do not invent a blended “overall coverage” percentage.
- Count a physical source file once in directory file totals, even when a `.phtml` file contributes to two coverage dimensions. Keep DOM presence, script branches and functions as separately labelled detail where available.

The existing [coverage guide](https://github.com/MageLens/MageLens/blob/HEAD/docs/coverage.md) defines the measurement boundaries that the new report must preserve.

## Proposed implementation

1. **Normalize the data.** Adapt PHP line data, Istanbul JavaScript data, template coverage data and XML line and declaration evidence into a shared file/directory model with source identity, run identity, counters and limitations. Inspect the template schema before assuming that every detail is available from its summary alone.
2. **Build directory aggregation.** Generate one tree from the eligible source inventory, including unvisited files. Apply deterministic path ordering and metric-specific totals at every ancestor.
3. **Replace the browsing interface.** Make the combined tree the primary content of `coverage/index.html`. Provide expandable directories, sortable coverage columns, search, breadcrumbs and file details without switching to a separate collector report.
4. **Unify file drill-down.** Open original source inside the same report. For mixed `.phtml` files, distinguish PHP execution from template/inline-script execution with explicit labels and a legend.
5. **Preserve exports and validity.** Keep machine-readable exports such as Clover for other tools. Publish the combined report only after the existing test, current-run and unchanged-source checks pass. Ensure a copied report bundle remains usable offline.

Useful starting points are the [PHP exporter](https://github.com/MageLens/MageLens/blob/HEAD/docker/php/report.php), [browser report pipeline](https://github.com/MageLens/MageLens/blob/HEAD/bin/report-browser.cjs) and [finalization checks](https://github.com/MageLens/MageLens/blob/HEAD/bin/finalize.cjs). This changes presentation and aggregation; it does not require replacing the collectors.

## Acceptance criteria

- One directory hierarchy displays PHP, JavaScript, template and XML coverage together for the project root, modules and nested directories.
- Directory counters reconcile exactly with descendant file counters for each metric, including mixed `.phtml` files, zero-hit files and directories with no eligible units.
- A user can move from a directory to its children and source details without opening a separate PHP, JavaScript, template or XML report.
- Search and sorting operate across the shared tree; paths with spaces and identical filenames in different directories resolve correctly.
- Template limitations remain visible, and DOM presence is never presented as execution.
- The report works when the complete bundle is copied to another machine and opened offline.
- Focused aggregation tests and browser navigation tests pass; the required release E2E matrix verifies unchanged collection results before release.

## Decisions and dependencies

Choose the directory interaction and shared data schema first. A single physical HTML file is a separate packaging decision; the required outcome is one combined report and browsing experience. Coordinate the source model with [IDE integration](IDE-Integration), and use [performance measurements](Telemetry-and-Performance) to check generation time and large-directory rendering.
