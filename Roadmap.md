MageLens development priorities, with a dedicated proposal for each area. All items are **planned**; the acceptance criteria below describe future work, not verified capabilities or delivery commitments.

| Initiative | Intended outcome | Main gap |
| --- | --- | --- |
| [Windows compatibility and E2E testing](Windows-Compatibility) | A documented Windows workflow backed by repeatable tests on Windows | Host integration, filesystem behavior and Windows browser access need validation |
| [macOS compatibility](macOS-Compatibility) | Verified workflows on Apple silicon and Intel Macs | Architecture, filesystem, certificate and host-tool behavior need recorded evidence |
| [One combined report by directory](Unified-Reports) | One directory tree showing PHP, JavaScript and template coverage together | The current overview links to three separate detailed reports |
| [IDE integration](IDE-Integration) | Run coverage and inspect results from the editor | Reliable execution, source mapping and result import need an integration |
| [Telemetry and performance auditing](Telemetry-and-Performance) | Explain where time and resources go, and detect regressions | Existing diagnostics do not provide a consistent performance history |
| [tester-army/e2e support discovery](Tester-Army-E2E-Support) | Determine how MageLens can support [tester-army/e2e](https://github.com/tester-army/e2e), with particular emphasis on telemetry | Investigate telemetry capabilities and gaps alongside compatibility, setup and coverage integration |
| [HTML5 markup validity audit](HTML5-Markup-Validity-Audit) | Detect invalid HTML markup in pages exercised by E2E tests | Define validation rules, capture relevant page states and integrate actionable findings into reports |
| [XML configuration usage coverage](XML-Configuration-Coverage) | Show evidence of XML declarations affecting application behavior | Preserve source provenance through merges and caches and define precise evidence for each configuration family |
| [EAV attribute usage coverage](EAV-Attribute-Usage-Coverage) | Represent installed EAV attributes as code and show how scenarios use them | Generate a reliable representation from installed metadata and distinguish actual usage from loading |
| [Machine readable reports](Machine-readable-reports) | Give AI agents precise coverage evidence through a portable SQLite report and deterministic queries | Versioned schema, evidence semantics, source validation and bounded query access need implementation |

## What exists today

The repository provides an isolated E2E harness and a twelve-combination matrix: Magento Open Source and Mage-OS, three storefront profiles, and Cypress and Playwright. The matrix checks application behavior, coverage integrity and runner recovery. Its existence alone does not establish Windows or macOS support; the checked-in GitHub workflow publishes releases and does not execute that matrix. See the [test guide](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/tests/README.md) and [workflow](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/.github/workflows/release.yml).

The current `coverage/index.html` presents summary metrics and links to separate PHP, JavaScript and template reports. The reporting initiative replaces that split browsing experience with **one combined directory hierarchy**, where all three coverage dimensions appear on each directory row. It does not mean merging historical test runs. See the [current overview generator](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/bin/report-index.cjs).

## Proposed delivery sequence

1. Establish Windows and macOS test environments and record the exact host configurations. These investigations can proceed independently.
2. Define the shared directory and file coverage model, then deliver the combined report. Preserve the different measurement meanings while presenting them together.
3. Build an initial IDE integration on the existing commands and exports, then reuse the combined report's source mapping and data model for richer editor views.
4. Add performance baselines during the compatibility work; expand them into repeatable audits and a history view as telemetry becomes available.

The sequence is a recommendation, not a fixed schedule. Each page identifies the work, dependencies, open decisions and evidence required for completion. No release dates or implementation status are implied.

## Shared completion standard

Changes must preserve original source files, exclude warm-up activity from coverage, and retain the checks that reject stale or incomplete results. Before a software release, run the complete required E2E matrix and other project-required checks against the final candidate. A smoke test helps development but does not replace that gate. See [project instructions](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/AGENTS.md).

Analysis baseline: MageLens commit [`8659943`](https://github.com/VitaliyBoyko/MageLens/commit/86599434e9596235d3432c39225a6ea1219ebed6), reviewed on 23 October 2026. These pages record source analysis and proposals; they do not claim that new compatibility or performance tests have run.
