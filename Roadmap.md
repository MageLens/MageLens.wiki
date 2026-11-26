MageLens development priorities, with a dedicated proposal for each area. The table includes changes implemented on [`release/next`](https://github.com/MageLens/MageLens/tree/release/next). See [What exists today](#what-exists-today) for platform support.

🟢 Completed · 🟡 Partially implemented · 🔵 Planned · ⚪ Not planned

| Initiative | Intended outcome | Status and remaining work |
| --- | --- | --- |
| [Branching](Branching) | Reuse shared test setup through checkpoints while preserving accurate PHP, JavaScript and template coverage | ⚪ Not planned · **Research complete.** Branching will not be implemented. |
| [Warden, DDEV and other container environments](Container-Environment-Support) | Run MageLens in existing container environments beyond Mark Shust's Docker Magento, starting with Warden and DDEV | 🔵 Planned · Environment integration, source mapping and coverage collection need adapters and E2E validation |
| [Symfony-based commerce platform support](Symfony-Commerce-Platform-Support) | Create a separate Symfony-oriented repository supporting Sylius, OroCommerce, Shopware and PrestaShop, with Twig template coverage | 🔵 Planned · Extract shared functionality into `MageLens/Core`; implement and validate platform-specific integrations and Twig coverage, accounting for each platform’s template system |
| [Historical image retention](Historical-Image-Retention) | Keep qualified prebuilt images available for older releases while managing registry growth | 🟢 Completed · [v1.9.4](https://github.com/MageLens/MageLens/releases/tag/v1.9.4) · version-specific lookup and safe retention implemented in [PR #45](https://github.com/MageLens/MageLens/pull/45) |
| [Fast and Debug modes (LLM-to-TDD)](CI-and-Debug-Modes) | Fast mode runs Magento in `production`; Debug mode supports test-driven development with an LLM (LLM-to-TDD) in `developer` mode | 🔵 Planned · Split Magento-backed CI test executions 50/50 between both modes; provide development helpers, diagnostics and performance baselines while preserving test and coverage correctness |
| E2E and functional testing handbook | Help teams design reliable, maintainable Magento tests with practical MageLens examples | 🔵 Planned · Create a best-practices handbook covering test strategy, isolated functional tests with mocked external integrations, release E2E tests, fixtures, assertions, coverage, CI and debugging |
| magerun database helpers and fixtures | Share database operations, helper commands and fixture creation across Cypress and Playwright through magerun, reusing the installed application's `app/etc/env.php` | 🔵 Planned · Replace separate Cypress and Playwright database adapters with a common CLI interface; validate fixture creation, cleanup and isolation |
| Optional showcase package | Decouple showcase code from MageLens production code and make it optional with `--demo` | 🔵 Planned · Extract the demo blog into a separate package, preferably using an existing open-source module for the showcase; ensure the showcase is installed and required for tests and CI |
| Coverage report link after execution | Open the generated `coverage/index.html` directly from the coverage run output | 🟢 Completed · [v1.9.4](https://github.com/MageLens/MageLens/releases/tag/v1.9.4) · publish through Magento `pub/media` and print the report URL after a successful run ([PR #52](https://github.com/MageLens/MageLens/pull/52)) |
| [Unified Report](Unified-Report) | Give PHP, JavaScript, XML and template reports the PHP report’s layout, navigation and light and dark themes | 🔵 Planned · Build the shared package for MageLens and PHPLens in [MageLens/Core#1](https://github.com/MageLens/Core/issues/1) |
| [One combined report by directory](Unified-Reports) | One directory tree showing PHP, JavaScript, template and XML coverage together | 🔵 Planned · The current overview links to four detailed reports. Directory and test views are planned |
| [IDE integration](IDE-Integration) | Run coverage and inspect results from the editor | 🔵 Planned · Reliable execution, source mapping and result import need an integration |
| [Telemetry and performance auditing](Telemetry-and-Performance) | Explain where time and resources go, and detect regressions | 🔵 Planned · Existing diagnostics do not provide a consistent performance history |
| [tester-army/e2e support discovery](Tester-Army-E2E-Support) | Discovery completed; dedicated support is not planned | ⚪ Not planned · Preserve test determinism |
| [HTML5 markup validity audit](HTML5-Markup-Validity-Audit) | Detect invalid HTML markup in pages exercised by E2E tests | 🟡 Partially implemented · Opt-in source validation and its report are implemented. Rendered DOM snapshots and template-source mapping remain future work |
| Lightweight HTML snapshots on failure | Preserve the last rendered page HTML so agents can inspect DOM structure, text, attributes and errors alongside screenshots | 🔵 Planned · Capture a small HTML snapshot before cleanup in both runners and associate it with the failed test and attempt |
| [Optional Less CSS Coverage](Optional-Less-CSS-Coverage) | Opt-in stylesheet usage coverage for Luma and Hyvä, with LESS/CSS source mapping where available | 🔵 Planned · Qualify browser collection, source mapping, report semantics and performance without adding overhead to ordinary runs |
| [Decouple Hyvä and Luma template and JavaScript coverage](Decouple-Hyva-and-Luma-Template-and-JavaScript-Coverage) | Collect and report template and JavaScript coverage independently for each storefront, with accurate source scope and totals | 🔵 Planned · Separate theme-specific integrations, preserve shared sources and validate inheritance, overrides and mixed-storefront runs |
| [Email template coverage](Email-Template-Coverage) | Show which filesystem and database email templates an E2E run rendered | 🔵 Planned · Identify the resolved module file, theme override or Admin-created database template for each render |
| [XML configuration and layout coverage](XML-Configuration-Coverage) | Trace observed runtime effects to their XML declarations | 🟡 Partially implemented · [Implemented scopes](XML-Configuration-Coverage#what-magelens-measures) include scoped configuration, observers, DI, layout, Admin UI, storefront and Admin routes, synchronous REST, ACL, menus and cron. Extension attributes, schema, queues and indexers are planned. |
| [EAV attribute usage coverage](EAV-Attribute-Usage-Coverage) | Represent installed EAV attributes as code and show how scenarios use them | 🔵 Planned · Generate a reliable representation from installed metadata and distinguish actual usage from loading |
| [Machine readable reports](Machine-readable-reports) | Give developers and AI agents precise coverage evidence through a portable SQLite report and deterministic queries | 🔵 Planned · Versioned schema, evidence semantics, source validation and bounded query access need implementation |
| [OSS-01 — Per-test full-stack coverage](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) | Navigate between tests, attempts and observed PHP, JavaScript, template and XML coverage | 🟡 Partially implemented · Private per-attempt evidence is implemented. Published test navigation and deterministic queries are planned |
| [OSS-02 — Change-aware coverage](https://github.com/MageLens/MageLens/wiki/Change%E2%80%90Aware-Coverage) | Inspect changed eligible points and observed covering tests | 🔵 Planned · **High priority:** source-validated Git diff queries with explicit scope and measurement limits |
| [OSS-03 — Coverage diagnostics for failed runs](Coverage-Diagnostics-for-Failed-Runs) | Inspect available evidence even when tests or collection fail | 🔵 Planned · **High priority:** distinguish test outcome from complete, partial, invalid or unavailable evidence |
| [OSS-04 — CLI and background process coverage](CLI-and-Background-Process-Coverage) | Measure controlled cron, queues, indexers and CLI work | 🟡 Partially implemented · Explicit CLI tests and supported cron XML effects are implemented. Wider worker coverage and job/message correlation remain planned |
| [OSS-05 — Parallel coverage collection and merging](Parallel-Coverage-Collection-and-Merging) | Combine independently collected shard evidence through supported interfaces | 🔵 Planned · **Medium priority:** validate compatible identities and expected shard/test inventories |
| [OSS-06 — Advanced PHP branch coverage](Advanced-PHP-Branch-Coverage) | Optionally inspect decision outcomes in selected PHP logic | 🔵 Planned · **Medium priority:** qualify collector capabilities, source mapping and measured overhead |

MageLens OSS owns accurate execution collection, portable evidence and deterministic access: SQLite reports, per-test attribution and factual lookups, Git diff coverage, failed-run diagnostics, HTTP/CLI/background collection, validated shard merging, optional PHP branches, XML configuration and EAV usage. Raw evidence, SQLite export and ordinary queries remain available to developers and external AI agents.

## Branching research

MageLens prototyped checkpoint branching to see whether shared setup could shorten test runs. In one paired trial, the background-capture run took 9.8% longer (46 seconds), with both runs still replaying setup. In two further cases, rerunning a candidate step took 5.4–7.4 seconds. The isolated database capture alone took 7.6 seconds, before restoring anything. Identical test steps could also reach different application states, preventing safe reuse. The prototype showed no verified net time savings, so branching is not planned.

## What exists today

**Linux and Windows support is complete.** Official host support covers Linux and [Windows through WSL2](Windows-Compatibility). Run Windows commands inside Ubuntu 24.04 and keep the project in the WSL Linux filesystem. The tested Windows profile is Mage-OS, Luma and Cypress with `--container-only`.

The release qualification matrix covers the eight combinations of platform, storefront and runner. Seven run on Linux and Mage-OS/Luma/Cypress runs on Windows. See the [qualification workflow](https://github.com/MageLens/MageLens/blob/HEAD/.github/workflows/ci.yml) and [test guide](https://github.com/MageLens/MageLens/blob/HEAD/tests/README.md).

**macOS Apple Silicon support is complete.** [Apple Silicon](macOS-Compatibility) (`darwin/arm64`) with Docker Desktop or Colima using `vz` and native `linux/arm64` containers is qualified across all eight matrix combinations with verified coverage equivalence across Cypress and Playwright. Intel macOS support is not planned; it was investigated, but performance was insufficient to justify support.

After a successful run, `coverage/index.html` links to PHP, JavaScript, template and [XML](XML-Configuration-Coverage) details. Open the printed report URL or [browse the live demo](https://magelens-coverage-demo.vitaliyboykostarkon.chatgpt.site/). The planned [shared directory view](Unified-Reports) will show these measures together at each path.

## Proposed delivery sequence

1. Define the shared directory and file coverage model, then deliver the combined report. Preserve the different measurement meanings while presenting them together.
2. Build an initial IDE integration on the existing commands and exports, then reuse the combined report's source mapping and data model for richer editor views.
3. Add performance baselines and expand them into repeatable audits and a history view as telemetry becomes available.

The sequence is a recommendation, not a fixed schedule. Each page identifies the work, dependencies, open decisions and evidence required for completion. No release dates or implementation status are implied.

### Coverage evidence dependencies

[SQLite foundation](Machine-readable-reports) → [failed-run diagnostics](Coverage-Diagnostics-for-Failed-Runs) and [per-test attribution](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) → [change-aware coverage](https://github.com/MageLens/MageLens/wiki/Change%E2%80%90Aware-Coverage) → [background collection](CLI-and-Background-Process-Coverage) and [validated shard merging](Parallel-Coverage-Collection-and-Merging) → [optional deeper PHP branch measurement](Advanced-PHP-Branch-Coverage).

This is dependency guidance, not a delivery schedule or a replacement for the existing sequence above. Background coverage can move earlier where critical behavior is asynchronous. XML and EAV usage should share test/attempt identity wherever their collectors support it, while preserving their separate evidence semantics.

## Shared completion standard

Changes must preserve original source files, exclude warm-up activity from coverage, and retain the checks that reject stale or incomplete results. Before a software release, run the complete required E2E matrix and other project-required checks against the final candidate. A smoke test helps development but does not replace that gate. See [project instructions](https://github.com/MageLens/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/AGENTS.md).

Feature-proposal analysis baseline: MageLens commit [`8659943`](https://github.com/MageLens/MageLens/commit/86599434e9596235d3432c39225a6ea1219ebed6), reviewed on 23 October 2026. Platform support was updated on 4 November 2026 using the v1.7.0 CI evidence linked above. Remaining proposals do not imply completed implementation or validation.
