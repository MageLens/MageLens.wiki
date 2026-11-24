MageLens development priorities, with a dedicated proposal for each area. Unless stated otherwise, the initiatives in the table are **planned**; their acceptance criteria describe future work. Completed platform support is recorded under [What exists today](#what-exists-today).

| Initiative | Intended outcome | Main gap |
| --- | --- | --- |
| [Branching](Branching) | Reuse shared test setup through checkpoints while preserving accurate PHP, JavaScript and template coverage | **Research complete.** Branching will not be implemented. |
| [Warden, DDEV and other container environments](Container-Environment-Support) | Run MageLens in existing container environments beyond Mark Shust's Docker Magento, starting with Warden and DDEV | Environment integration, source mapping and coverage collection need adapters and E2E validation |
| [Symfony-based commerce platform support](Symfony-Commerce-Platform-Support) | Create a separate Symfony-oriented repository supporting Sylius, OroCommerce, Shopware and PrestaShop, with Twig template coverage | Extract shared functionality into `MageLens/Core`; implement and validate platform-specific integrations and Twig coverage, accounting for each platform’s template system |
| [Historical image retention](Historical-Image-Retention) | Keep qualified prebuilt images available for older releases while managing registry growth | **Completed in [v1.9.4](https://github.com/MageLens/MageLens/releases/tag/v1.9.4):** version-specific lookup and safe retention implemented in [PR #45](https://github.com/MageLens/MageLens/pull/45) |
| [CI and Debug modes](CI-and-Debug-Modes) | Optimize unattended runs for performance and provide development and debugging helpers | Define execution modes, asynchronous probes, diagnostics and performance baselines while preserving test and coverage correctness |
| E2E and functional testing handbook | Help teams design reliable, maintainable Magento tests with practical MageLens examples | Create a best-practices handbook covering test strategy, isolated functional tests with mocked external integrations, release E2E tests, fixtures, assertions, coverage, CI and debugging |
| magerun database helpers and fixtures | Share database operations, helper commands and fixture creation across Cypress and Playwright through magerun, reusing the installed application's `app/etc/env.php` | Replace separate Cypress and Playwright database adapters with a common CLI interface; validate fixture creation, cleanup and isolation |
| Optional showcase package | Decouple showcase code from MageLens production code and make it optional with `--demo` | Extract the demo blog into a separate package, preferably using an existing open-source module for the showcase; ensure the showcase is installed and required for tests and CI |
| Coverage report link after execution | Open the generated `coverage/index.html` directly from the coverage run output | **Completed in [v1.9.4](https://github.com/MageLens/MageLens/releases/tag/v1.9.4):** publish through Magento `pub/media` and print the report URL after a successful run ([PR #52](https://github.com/MageLens/MageLens/pull/52)) |
| [One combined report by directory](Unified-Reports) | One directory tree showing PHP, JavaScript and template coverage together | The current overview links to three separate detailed reports |
| [IDE integration](IDE-Integration) | Run coverage and inspect results from the editor | Reliable execution, source mapping and result import need an integration |
| [Telemetry and performance auditing](Telemetry-and-Performance) | Explain where time and resources go, and detect regressions | Existing diagnostics do not provide a consistent performance history |
| [tester-army/e2e support discovery](Tester-Army-E2E-Support) | Discovery completed; dedicated support is not planned | Preserve test determinism |
| [HTML5 markup validity audit](HTML5-Markup-Validity-Audit) | Detect invalid HTML markup in pages exercised by E2E tests | Define validation rules, capture relevant page states and integrate actionable findings into reports |
| Lightweight HTML snapshots on failure | Preserve the last rendered page HTML so agents can inspect DOM structure, text, attributes and errors alongside screenshots | Capture a small HTML snapshot before cleanup in both runners and associate it with the failed test and attempt |
| [Optional Less CSS Coverage](Optional-Less-CSS-Coverage) | Opt-in stylesheet usage coverage for Luma and Hyvä, with LESS/CSS source mapping where available | Qualify browser collection, source mapping, report semantics and performance without adding overhead to ordinary runs |
| [Decouple Hyvä and Luma template and JavaScript coverage](Decouple-Hyva-and-Luma-Template-and-JavaScript-Coverage) | Collect and report template and JavaScript coverage independently for each storefront, with accurate source scope and totals | Separate theme-specific integrations, preserve shared sources and validate inheritance, overrides and mixed-storefront runs |
| [Email template coverage](Email-Template-Coverage) | Show which filesystem and database email templates an E2E run rendered | Identify the resolved module file, theme override or Admin-created database template for each render |
| [XML configuration usage coverage](XML-Configuration-Coverage) | Show evidence of XML declarations affecting application behavior | Preserve source provenance through merges and caches and define precise evidence for each configuration family |
| [EAV attribute usage coverage](EAV-Attribute-Usage-Coverage) | Represent installed EAV attributes as code and show how scenarios use them | Generate a reliable representation from installed metadata and distinguish actual usage from loading |
| [Machine readable reports](Machine-readable-reports) | Give developers and AI agents precise coverage evidence through a portable SQLite report and deterministic queries | Versioned schema, evidence semantics, source validation and bounded query access need implementation |
| [OSS-01 — Per-test full-stack coverage](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) | Navigate between tests, attempts and observed PHP, JavaScript and template execution | **High priority:** reliable attribution across requests, retries and parallel execution |
| [OSS-02 — Change-aware coverage](https://github.com/MageLens/MageLens/wiki/Change%E2%80%90Aware-Coverage) | Inspect changed eligible points and observed covering tests | **High priority:** source-validated Git diff queries with explicit scope and measurement limits |
| [OSS-03 — Coverage diagnostics for failed runs](Coverage-Diagnostics-for-Failed-Runs) | Inspect available evidence even when tests or collection fail | **High priority:** distinguish test outcome from complete, partial, invalid or unavailable evidence |
| [OSS-04 — CLI and background process coverage](CLI-and-Background-Process-Coverage) | Measure controlled cron, queues, indexers and CLI work | **High priority:** bounded collection, reliable job correlation and cleanup |
| [OSS-05 — Parallel coverage collection and merging](Parallel-Coverage-Collection-and-Merging) | Combine independently collected shard evidence through supported interfaces | **Medium priority:** validate compatible identities and expected shard/test inventories |
| [OSS-06 — Advanced PHP branch coverage](Advanced-PHP-Branch-Coverage) | Optionally inspect decision outcomes in selected PHP logic | **Medium priority:** qualify collector capabilities, source mapping and measured overhead |

MageLens OSS owns accurate execution collection, portable evidence and deterministic access: SQLite reports, per-test attribution and factual lookups, Git diff coverage, failed-run diagnostics, HTTP/CLI/background collection, validated shard merging, optional PHP branches, XML configuration and EAV usage. Raw evidence, SQLite export and ordinary queries remain available to developers and external AI agents.

## Branching research

MageLens prototyped checkpoint branching to see whether shared setup could shorten test runs. In one paired trial, the background-capture run took 9.8% longer (46 seconds), with both runs still replaying setup. In two further cases, rerunning a candidate step took 5.4–7.4 seconds. The isolated database capture alone took 7.6 seconds, before restoring anything. Identical test steps could also reach different application states, preventing safe reuse. The prototype showed no verified net time savings, so branching is not planned.

## What exists today

**Linux and Windows support is complete.** Official host support covers Linux and [Windows through WSL2](Windows-Compatibility). Run Windows commands inside Ubuntu 24.04 and keep the project in the WSL Linux filesystem. The tested Windows profile is Mage-OS, Luma and Cypress with `--container-only`.

GitHub Actions runs nine installations: all eight Linux combinations of Magento Open Source/Mage-OS, Luma/Hyvä CSP and Cypress/Playwright, plus the Windows profile. The required gate checks 63 acceptance scenarios, coverage equality, source preservation and runner recovery. See the [passing v1.7.0 CI run](https://github.com/MageLens/MageLens/actions/runs/41421565922), [test guide](https://github.com/MageLens/MageLens/blob/v1.7.0/tests/README.md) and [CI workflow](https://github.com/MageLens/MageLens/blob/v1.7.0/.github/workflows/ci.yml).

**macOS Apple Silicon support is complete.** [Apple Silicon](macOS-Compatibility) (`darwin/arm64`) with Docker Desktop or Colima using `vz` and native `linux/arm64` containers is qualified across all eight matrix combinations with verified coverage equivalence across Cypress and Playwright. Intel macOS support is not planned; it was investigated, but performance was insufficient to justify support.

After a successful coverage run, MageLens prints a URL to the report published through Magento `pub/media`; existing installations need to rerun installation with their saved platform, theme and runner flags. The current `coverage/index.html` presents summary metrics and links to separate PHP, JavaScript and template reports. The reporting initiative replaces that split browsing experience with **one combined directory hierarchy**, where all three coverage dimensions appear on each directory row. It does not mean merging historical test runs. See the [current overview generator](https://github.com/MageLens/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/bin/report-index.cjs).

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
