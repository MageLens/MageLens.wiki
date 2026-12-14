[**MageLens v1.11.1**](https://github.com/MageLens/MageLens/releases/tag/v1.11.1) is the current stable release. Updated 14 December 2026. [Try the demo](Home#try-the-demo-in-one-command) · [Browse the live reports](https://magelens.github.io/MageLens/) · [Check host and PHP support](#what-exists-today)

## Shipped in the 1.11 series

| Initiative | Available in v1.11.1 |
| --- | --- |
| 🟢 [Warden and DDEV](Container-Environment-Support) | Run Playwright coverage against an existing local store. The adapters restore services after the run. Cypress support is tracked separately below. |
| 🟢 [PHP 8.4 and 8.5](https://github.com/MageLens/MageLens/blob/v1.11.1/README.md#docker-compose) | New Compose stores default to 8.5. Select either version with `--php 8.4` or `--php 8.5`. Reinstallation keeps the saved version. Both are available for AMD64 and ARM64. |
| 🟢 [Optional one-command demo](Home#try-the-demo-in-one-command) | `./install.sh --demo` installs Magefan Blog 2.12.4 and [SampleTests v2.1.0](https://github.com/MageLens/SampleTests/releases/tag/v2.1.0), runs 11 journeys and generates coverage. Tests prepare data [on demand](Best-Practices#15-prepare-browser-fixtures-outside-coverage). |
| 🟢 [Unified report](Unified-Report) | Switch between **By language**, **By directory** and **By test** with shared navigation and source highlighting. [View switcher](https://github.com/MageLens/MageLens/issues/100) · [Core renderer](https://github.com/MageLens/Core/issues/1) |
| 🟢 [Coverage by directory](Unified-Reports) | Inspect PHP, JavaScript, template and XML coverage in the same source tree. Combined totals count each measured source line once. |
| 🟢 [SQLite coverage database](Machine-readable-reports) | `--include-machine-report` writes `coverage/report.sqlite` and `coverage/schema.sql`. Query totals, eligible points, missed code and test attempts. [#68](https://github.com/MageLens/MageLens/issues/68) |
| 🟢 [OSS-01 — Per-test full-stack coverage](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) | Browse individual browser and CLI attempts, separate retries and shared work, and query which tests reached a file. [Attribution limits](https://github.com/MageLens/MageLens/blob/v1.11.1/compose/docs/coverage.md#per-test-attribution) |
| 🟢 [HTML snapshots on failure](Coverage-Diagnostics-for-Failed-Runs) | Inspect the failed page alongside Cypress and Playwright screenshots. Validated coverage can still publish when a test fails. The command exits with an error. |
| 🟢 [Local run measurements](Telemetry-and-Performance) | Add `--measure` to `--include-machine-report` for stage timings, outcomes, environment and sizes in SQLite. [#96](https://github.com/MageLens/MageLens/issues/96) |

## What exists today

[Release qualification](https://github.com/MageLens/MageLens/actions/runs/49160070972) covered **eight Compose combinations**, with 64 browser and 24 CLI scenarios. Seven ran on Linux and one on Windows. The gate compared coverage across all combinations, including full results within each theme.

| Host | Platform | Storefront | Cypress | Playwright |
| --- | --- | --- | --- | --- |
| Linux | Magento Open Source | Luma | PHP 8.4 | PHP 8.5 |
| Linux | Magento Open Source | Hyvä CSP | PHP 8.4 | PHP 8.4 |
| Linux | Mage-OS | Hyvä CSP | PHP 8.5 | PHP 8.4 |
| Linux | Mage-OS | Luma | — | PHP 8.4 |
| [Windows with WSL2](Windows-Compatibility) | Mage-OS | Luma | PHP 8.4 | — |

The table shows the profiles exercised in release CI. A dash means that the job did not run on this host. Windows uses Ubuntu 24.04 under WSL2, a checkout in the Linux filesystem and `--container-only`.

- **Existing stores.** [Warden 0.16.1 and DDEV 1.25.6](Container-Environment-Support) each have a separate required Linux check with Mage-OS, PHP 8.4, Luma and Playwright.
- **[Apple Silicon](macOS-Compatibility).** All eight Compose combinations are supported with native `linux/arm64` containers on Docker Desktop or Colima using `vz`. macOS validation is separate from the automated matrix. Intel Mac support is not planned.
- **Public demo.** The [showcase](https://magelens.github.io/MageLens/) publishes both Luma reports. Each runner passed all 11 Blog journeys. The regular Hyvä CSP release checks are separate from the proposed Hyvä Blog showcase.

[Qualification workflow](https://github.com/MageLens/MageLens/blob/v1.11.1/.github/workflows/ci.yml) · [Test guide](https://github.com/MageLens/MageLens/blob/v1.11.1/tests/README.md) · [Installation options](https://github.com/MageLens/MageLens/blob/v1.11.1/README.md#quick-start)

## Remaining work

🟡 Partially implemented · 🔵 Planned or in development. Open pull requests describe work in progress. No release dates are assigned here.

| Initiative | Intended outcome | Status and remaining work |
| --- | --- | --- |
| [Cypress on Warden and DDEV](https://github.com/MageLens/MageLens/issues/172) | Run existing Cypress suites without converting them to Playwright | 🔵 Open · Validate both adapters with Cypress |
| [Hyvä CSP Blog showcase](https://github.com/MageLens/MageLens/issues/183) | Publish both runners alongside the Luma reports | 🔵 Open · Verify public dependencies, sidebar search and tag-cloud behavior |
| [PHP 8.6](https://github.com/MageLens/MageLens/blob/v1.11.1/README.md#docker-compose) | Add a third Compose PHP version | 🔵 Planned · PCOV support alone does not qualify the installer |
| [Fast and Debug modes (LLM-to-TDD)](CI-and-Debug-Modes) | Production-mode CI and developer-mode feedback with consistent coverage | 🔵 In development · [Installation modes](https://github.com/MageLens/MageLens/pull/161), [compression](https://github.com/MageLens/MageLens/pull/166) and [validation](https://github.com/MageLens/MageLens/issues/138) |
| [OSS-02 — Change-aware coverage](https://github.com/MageLens/MageLens/wiki/Change%E2%80%90Aware-Coverage) | Find changed lines and the tests that exercised them | 🔵 High priority · Match Git diffs to measured source and scope. [#95](https://github.com/MageLens/MageLens/issues/95) |
| [OSS-03 — Coverage diagnostics for failed runs](Coverage-Diagnostics-for-Failed-Runs) | Retain useful evidence when collection is incomplete | 🟡 High priority · Test failures are handled. Interrupted runs publish no new report. Broader partial diagnostics remain proposed. [#97](https://github.com/MageLens/MageLens/issues/97) |
| [IDE integration](IDE-Integration) | Launch coverage and open results in the editor | 🔵 Planned · [Map Clover paths to the host](https://github.com/MageLens/MageLens/issues/99) and add editor integration |
| [Telemetry and performance auditing](Telemetry-and-Performance) | Compare runs and identify regressions | 🟡 Local measurements shipped. Persistent history, baselines and performance audits remain proposed |
| [Machine-readable queries](Machine-readable-reports#remaining-work) | Provide convenient, bounded access to coverage data | 🟡 SQL views shipped. A dedicated query CLI and change-aware analysis remain proposals |
| [E2E and functional testing handbook](Best-Practices) | Help teams design maintainable Magento tests | 🟡 Best practices cover journeys, fixtures, CI and TDD. More worked examples and debugging guidance remain useful |
| magerun database helpers and fixtures | Share database operations, helper commands and fixture creation across Cypress and Playwright through magerun, reusing the installed application's `app/etc/env.php` | 🔵 Planned · Replace separate Cypress and Playwright database adapters with a common CLI interface; validate fixture creation, cleanup and isolation |
| [Symfony-based commerce platform support](Symfony-Commerce-Platform-Support) | Create a separate Symfony-oriented repository supporting Sylius, OroCommerce, Shopware and PrestaShop, with Twig template coverage | 🔵 Planned · Build on the shared renderer and adapters in `MageLens/Core`. Implement and validate platform-specific integrations and Twig coverage, accounting for each platform’s template system |
| [HTML5 markup validity audit](HTML5-Markup-Validity-Audit) | Detect invalid HTML markup in pages exercised by E2E tests | 🟡 Partially implemented · Opt-in source validation and its report are implemented. Rendered DOM snapshots and template-source mapping remain future work |
| [Optional Less CSS Coverage](Optional-Less-CSS-Coverage) | Opt-in stylesheet usage coverage for Luma and Hyvä, with LESS/CSS source mapping where available | 🔵 Planned · Qualify browser collection, source mapping, report semantics and performance without adding overhead to ordinary runs |
| [Decouple Hyvä and Luma template and JavaScript coverage](Decouple-Hyva-and-Luma-Template-and-JavaScript-Coverage) | Collect and report template and JavaScript coverage independently for each storefront, with accurate source scope and totals | 🔵 Planned · Separate theme-specific integrations, preserve shared sources and validate inheritance, overrides and mixed-storefront runs |
| [Email template coverage](Email-Template-Coverage) | Show which filesystem and database email templates an E2E run rendered | 🔵 Planned · Identify the resolved module file, theme override or Admin-created database template for each render |
| [XML configuration and layout coverage](XML-Configuration-Coverage) | Trace observed runtime effects to their XML declarations | 🟡 Partially implemented · [Implemented scopes](XML-Configuration-Coverage#what-magelens-measures) include scoped configuration, observers, DI, layout, Admin UI, storefront and Admin routes, synchronous REST, ACL, menus and cron. Extension attributes, schema, queues and indexers are planned. |
| [EAV attribute usage coverage](EAV-Attribute-Usage-Coverage) | Represent installed EAV attributes as code and show how scenarios use them | 🔵 Planned · Generate a reliable representation from installed metadata and distinguish actual usage from loading |
| [OSS-04 — CLI and background process coverage](CLI-and-Background-Process-Coverage) | Measure controlled cron, queues, indexers and CLI work | 🟡 Partially implemented · Explicit CLI tests and supported cron XML effects are implemented. Wider worker coverage and job/message correlation remain planned |
| [OSS-05 — Parallel coverage collection and merging](Parallel-Coverage-Collection-and-Merging) | Combine independently collected shard evidence through supported interfaces | 🔵 Planned · **Medium priority:** validate compatible identities and expected shard/test inventories |
| [OSS-06 — Advanced PHP branch coverage](Advanced-PHP-Branch-Coverage) | Optionally inspect decision outcomes in selected PHP logic | 🔵 Planned · **Medium priority:** qualify collector capabilities, source mapping and measured overhead |

## Earlier decisions

| Initiative | Intended outcome | Status |
| --- | --- | --- |
| [Historical image retention](Historical-Image-Retention) | Keep qualified prebuilt images available for older releases while managing registry growth | 🟢 Completed · [v1.9.4](https://github.com/MageLens/MageLens/releases/tag/v1.9.4) · version-specific lookup and safe retention implemented in [PR #45](https://github.com/MageLens/MageLens/pull/45) |
| Coverage report link after execution | Open the generated `coverage/index.html` directly from the coverage run output | 🟢 Completed · [v1.9.4](https://github.com/MageLens/MageLens/releases/tag/v1.9.4) · publish through Magento `pub/media` and print the report URL after a successful run ([PR #52](https://github.com/MageLens/MageLens/pull/52)) |
| [Branching](Branching) | Reuse shared test setup through checkpoints while preserving accurate PHP, JavaScript and template coverage | ⚪ Not planned · **Research complete.** Branching will not be implemented. |
| [tester-army/e2e support discovery](Tester-Army-E2E-Support) | Discovery completed; dedicated support is not planned | ⚪ Not planned · Preserve test determinism |

## Branching research

MageLens prototyped checkpoint branching to see whether shared setup could shorten test runs. In one paired trial, the background-capture run took 9.8% longer (46 seconds), with both runs still replaying setup. In two further cases, rerunning a candidate step took 5.4–7.4 seconds. The isolated database capture alone took 7.6 seconds, before restoring anything. Identical test steps could also reach different application states, preventing safe reuse. The prototype showed no verified net time savings, so branching is not planned.

## Proposed delivery sequence

The shared reports, per-test navigation and local measurements are available. IDE integration can build on source mapping and existing exports. Performance auditing can build on repeatable baselines and saved stage measurements. The order can change as the work progresses.

### Coverage evidence dependencies

[SQLite](Machine-readable-reports) and [per-test attribution](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) provide the starting point for [change-aware coverage](https://github.com/MageLens/MageLens/issues/95) and deeper [failure diagnostics](Coverage-Diagnostics-for-Failed-Runs). [Background work](CLI-and-Background-Process-Coverage) and [shard merging](Parallel-Coverage-Collection-and-Merging) need validated identities across jobs. [Optional PHP branch coverage](Advanced-PHP-Branch-Coverage) requires its own accuracy and overhead checks.

Keep raw evidence, SQLite export and ordinary queries accessible to developers and external agents. XML and EAV observations should share attempt identity wherever their collectors support it, while retaining their separate measurement rules.

## Shared completion standard

Changes must preserve original source files, exclude warm-up activity from coverage, and retain the checks that reject stale or incomplete results. Before a software release, run the complete required E2E matrix and other project-required checks against the final candidate. A smoke test helps development but does not replace that gate. See [project instructions](https://github.com/MageLens/MageLens/blob/v1.11.1/AGENTS.md).

The [original proposal baseline](https://github.com/MageLens/MageLens/commit/86599434e9596235d3432c39225a6ea1219ebed6) dates from 23 October 2026. The release status above reflects v1.11.1.