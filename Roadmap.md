<!-- Copyright (c)  MageLens -->

[**MageLens v1.12.1**](https://github.com/MageLens/MageLens/releases/tag/v1.12.1) is the current stable release, published 23 December 2026. [Try the demo](Home#try-the-demo-in-one-command) · [Upgrade from v1.11.1](Home#upgrade-an-existing-installation) · [Check host and PHP support](#what-exists-today)

## Shipped in the 1.12 series

The stable release includes the v1.12.0 prerelease changes and adds verified Alpine binding coverage to the Hyvä CSP demo.

| Initiative | Available in v1.12.1 |
| --- | --- |
| 🟢 [Mage-OS by default](https://github.com/MageLens/MageLens/issues/192) | A new Compose store starts with Mage-OS, Luma and Cypress without Marketplace keys. Use `--magento` for Magento Open Source. |
| 🟢 [Fast and Debug modes](CI-and-Debug-Modes) | Fast uses Magento production mode and compressed PHP records. Install with `--debug` for developer mode, the Cypress Runner UI and raw records. |
| 🟢 [Copy a running Mark Shust store](Container-Environment-Support#copy-a-running-mark-shust-store) | Preview with `./install.sh --from-markshust ../my-shop --dry-run`. Copy the application, media and database into an independent Docker project. |
| 🟢 [Cypress on Warden and DDEV](Container-Environment-Support) | Both adapters accept `--cypress` on an existing store. Playwright remains the default. [#172](https://github.com/MageLens/MageLens/issues/172) |
| 🟢 [Mage-OS Blog demo](Home#try-the-demo-in-one-command) | `./install.sh --demo` runs 10 storefront and Admin journeys. [Live reports](https://magelens.github.io/MageLens/) cover Luma and Hyvä CSP with both runners. [#183](https://github.com/MageLens/MageLens/issues/183) |
| 🟢 [Hyvä CSP demo bindings](Unified-Report#inspect-the-customer-menu) | The article journey opens and closes My Account. Both Hyvä reports show 5/5 measured template lines covered. [#234](https://github.com/MageLens/MageLens/issues/234) |
| 🟢 [Unmeasured templates](Machine-readable-reports#check-the-evidence-first) | Execution and DOM presence show **N/A** when no observations arrive. SQLite schema v2 keeps the inventory and excludes unmeasured units from totals and missed code. [#220](https://github.com/MageLens/MageLens/issues/220) |
| 🟢 [Configuration validation](Coverage-Diagnostics-for-Failed-Runs#when-tests-change-configuration) | MageLens identifies changed overrides, accepts verified restores and keeps independently validated reports for local inspection. [#229](https://github.com/MageLens/MageLens/issues/229) |
| 🟢 [Cron and REST coverage](XML-Configuration-Coverage#what-magelens-measures) | Track cron schedules resolved through `<config_path>` and REST service entry through generated interceptors. |

## Shipped in the 1.11 series

| Initiative | Available since 1.11 |
| --- | --- |
| 🟢 [Warden and DDEV](Container-Environment-Support) | Run Playwright coverage against an existing local store and restore services after the run. |
| 🟢 [PHP 8.4 and 8.5](https://github.com/MageLens/MageLens/blob/v1.12.1/README.md#docker-compose) | New Compose stores default to 8.5. Select either version with `--php 8.4` or `--php 8.5`. Reinstallation keeps the saved version. Both are available for AMD64 and ARM64. |
| 🟢 [Optional one-command demo](Home#try-the-demo-in-one-command) | Install the demo, run its tests and generate coverage with one command. Each test prepares its data [on demand](Best-Practices#15-prepare-browser-fixtures-outside-coverage). |
| 🟢 [Unified report](Unified-Report) | Switch between **By language**, **By directory** and **By test** with shared navigation and source highlighting. [View switcher](https://github.com/MageLens/MageLens/issues/100) · [Core renderer](https://github.com/MageLens/Core/issues/1) |
| 🟢 [Coverage by directory](Unified-Reports) | Inspect PHP, JavaScript, template and XML coverage in the same source tree. Combined totals count each measured source line once. |
| 🟢 [SQLite coverage database](Machine-readable-reports) | `--include-machine-report` writes `coverage/report.sqlite` and `coverage/schema.sql`. Query totals, eligible points, missed code and test attempts. [#68](https://github.com/MageLens/MageLens/issues/68) |
| 🟢 [OSS-01 — Per-test full-stack coverage](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) | Browse individual browser and CLI attempts, separate retries and shared work, and query which tests reached a file. [Attribution limits](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#per-test-attribution) |
| 🟢 [HTML snapshots on failure](Coverage-Diagnostics-for-Failed-Runs) | Inspect the failed page alongside Cypress and Playwright screenshots. Validated coverage can still publish when a test fails. The command exits with an error. |
| 🟢 [Local run measurements](Telemetry-and-Performance) | Add `--measure` to `--include-machine-report` for stage timings, outcomes, environment and sizes in SQLite. [#96](https://github.com/MageLens/MageLens/issues/96) |

## What exists today

[Release qualification](https://github.com/MageLens/MageLens/actions/runs/51348825615) covered **eight Fast mode combinations** with 64 browser and 24 CLI scenarios. Seven ran on Linux and one on Windows. The four reports for each theme matched, including measurement warnings. Each Cypress case also passed all 11 runner regressions.

| Host | Platform | Storefront | Cypress | Playwright |
| --- | --- | --- | --- | --- |
| Linux | Magento Open Source | Luma | PHP 8.4 | PHP 8.5 |
| Linux | Magento Open Source | Hyvä CSP | PHP 8.4 | PHP 8.4 |
| Linux | Mage-OS | Hyvä CSP | PHP 8.5 | PHP 8.4 |
| Linux | Mage-OS | Luma | — | PHP 8.4 |
| [Windows with WSL2](Windows-Compatibility) | Mage-OS | Luma | PHP 8.4 | — |

The table shows the profiles exercised in release CI. A dash means that the job did not run on this host. Windows uses Ubuntu 24.04 under WSL2, a checkout in the Linux filesystem and `--container-only`.

- **[Debug mode](https://github.com/MageLens/MageLens/actions/runs/51348825615/job/158639500139).** A separate Linux job ran Mage-OS, Luma and Playwright with PHP 8.4 in Magento developer mode.
- **Existing stores.** [Warden 0.16.1 and DDEV 1.25.6](Container-Environment-Support) each passed separate Linux checks with Cypress and Playwright on Mage-OS, PHP 8.4 and Luma.
- **[Apple Silicon](macOS-Compatibility).** All eight Compose combinations are supported with native `linux/arm64` containers on Docker Desktop or Colima using `vz`. macOS validation is separate from the automated matrix. Intel Mac support is not planned.
- **Public demo.** The [release workflow](https://github.com/MageLens/MageLens/actions/runs/51373142797) ran the Blog demo separately. All four theme and runner combinations passed 10/10 journeys each.

[Qualification workflow](https://github.com/MageLens/MageLens/blob/v1.12.1/.github/workflows/ci.yml) · [Test guide](https://github.com/MageLens/MageLens/blob/v1.12.1/tests/README.md) · [Installation options](https://github.com/MageLens/MageLens/blob/v1.12.1/README.md#quick-start)

## Remaining work

🟡 Partially implemented · 🔵 Planned or in development. Open pull requests describe work in progress. No release dates are assigned here.

| Initiative | Intended outcome | Status and remaining work |
| --- | --- | --- |
| [PHP 8.6](https://github.com/MageLens/MageLens/blob/v1.12.1/README.md#docker-compose) | Add a third Compose PHP version | 🔵 Planned · PCOV support alone does not qualify the installer |
| [Filter tests by source file](https://github.com/MageLens/MageLens/issues/239) | Decide which tests to rerun first after editing a file | 🔵 Planned · Select a file in the [unified report](Unified-Report) to see which tests reached it in that run, including retries and outcomes |
| [OSS-02 — Change-aware coverage](https://github.com/MageLens/MageLens/wiki/Change%E2%80%90Aware-Coverage) | Find changed lines and the tests that exercised them | 🔵 High priority · Match Git diffs to measured source and scope. [#95](https://github.com/MageLens/MageLens/issues/95) |
| [OSS-03 — Coverage diagnostics for failed runs](Coverage-Diagnostics-for-Failed-Runs) | Retain useful evidence when collection is incomplete | 🟡 High priority · Validated coverage can publish after failed tests. Configuration drift leaves private evidence. Broader diagnostics for incomplete collection remain proposed. [#97](https://github.com/MageLens/MageLens/issues/97) |
| [Configuration changes during tests](https://github.com/MageLens/MageLens/issues/237) | Preserve coverage when a test intentionally leaves a changed database override | 🟡 [In development](https://github.com/MageLens/MageLens/pull/238) · v1.12.1 still requires restoration before the suite ends |
| [Shared Core tools](https://github.com/MageLens/MageLens/issues/195) | Share tooling across MageLens projects | 🟡 [Core 0.4.0](https://github.com/MageLens/Core/tree/v0.4.0/browser-runner) builds both browser runners and maintains the Cypress patch and regressions. Shared tooling for JavaScript, PHP, project names and warm-up remains on the roadmap. |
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

Changes must preserve original source files, exclude warm-up activity from coverage, and retain the checks that reject stale or incomplete results. Before a software release, run the complete required E2E matrix and other project-required checks against the final candidate. A smoke test helps development but does not replace that gate. See [project instructions](https://github.com/MageLens/MageLens/blob/v1.12.1/AGENTS.md).

The [original proposal baseline](https://github.com/MageLens/MageLens/commit/86599434e9596235d3432c39225a6ea1219ebed6) dates from 23 October 2026. The release status above reflects v1.12.1.