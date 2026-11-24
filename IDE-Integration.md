[← Roadmap](Roadmap)

**Status: planned.** Let a developer run MageLens coverage, inspect results and navigate to the relevant source without repeatedly switching between the editor, terminal and report directories.

## Current position and opportunity

MageLens already exposes a shared `./bin/run-coverage` command and generates PHP Clover XML at `coverage/php/clover.xml`, JavaScript coverage data, template results, an [XML configuration and layout report](XML-Configuration-Coverage) and a summary. The PHP exporter identifies sources under `/source`, while the editable project lives under `src/`; reliable path mapping is therefore central to integration. See the [PHP exporter](https://github.com/MageLens/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/docker/php/report.php) and [coverage command](https://github.com/MageLens/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/bin/run-coverage).

PhpStorm is a useful first candidate: it supports external Clover coverage suites, and MageLens already links to the author's Magento PhpStorm plugin, whose documented features include Magento navigation and CLI-wrapper discovery. Extending that plugin versus creating a separate integration still requires a design decision. Neither source establishes a completed MageLens integration. [PhpStorm coverage documentation](https://www.jetbrains.com/help/phpstorm/running-test-with-coverage.html), [existing plugin](https://github.com/VitaliyBoyko/magento2-phpstorm-plugin).

## Proposed first increment

Provide a project action that discovers the MageLens root and saved installation profile, runs the existing coverage command, streams output, and opens the combined report on success. Show the selected platform/theme/runner before execution and expose the existing refresh options without silently reinstalling or changing the profile.

Prototype PHP Clover import with a source-mapping adapter. Verify that clicking an uncovered line opens the original file at the correct location before promising editor annotations for every coverage type. Keep the first increment small enough to validate with real Magento projects.

## Work to complete

| Area | Required behavior |
| --- | --- |
| Project discovery | Resolve the MageLens checkout separately from its nested Magento root; detect missing installation and unsupported report versions |
| Execution | Invoke the existing wrapper with an argument list and correct working directory; show progress, failure output and artifact locations |
| Concurrency and stop | Respect the workflow lock; propagate cancellation so collection and fixture cleanup can complete, then report the actual exit state |
| Source mapping | Translate container/report paths to local or WSL project paths, preserving source hashes and rejecting paths outside the project |
| Result import | Import only completed, valid runs; show the last successful result as stale when files change or a later run fails |
| Coverage presentation | Reuse the shared model for directory totals and file navigation; keep PHP, JavaScript, template, XML and DOM measurements distinct |

The current command runs the installed suite. Per-file, per-test and automatic-on-save execution are separate future capabilities: an IDE must not present them as supported merely by wrapping the CLI.

## Later increments

Add directory coverage inside the IDE using the [combined report](Unified-Reports) model, then editor annotations for JavaScript and template execution where the IDE APIs support accurate mapping. Mixed `.phtml` files need explicit PHP/template distinctions. Consider a VS Code adapter after the command/result contract is stable; do not couple the data model to one editor.

## Acceptance criteria

- From the IDE, both Cypress and Playwright installations can run their full selected suite and expose progress and failures correctly.
- Successful completion opens the combined report; a failed, cancelled, skipped or incomplete run is never shown as fresh successful coverage.
- PHP import is demonstrated on actual generated Clover data, with correct navigation into the original `src/` files.
- Directory and file navigation handles nested projects, spaces in paths and the declared Linux/macOS/Windows-WSL workflows.
- Source edits mark old annotations stale; reopening the IDE restores state without launching a test run unexpectedly.
- Cancellation preserves cleanup behavior, and a second invocation cannot bypass the existing workflow lock.
- The supported IDE builds and host configurations are documented from actual integration tests.

## Decisions and dependencies

Select the first IDE and extension home; PhpStorm is a recommendation, not a commitment. Basic run/open support can start independently, while rich directory and template views depend on the shared report model. Validate Windows mapping with [Windows compatibility](Windows-Compatibility), and macOS execution with [macOS compatibility](macOS-Compatibility).
