[← Roadmap](Roadmap)

**Status: planned.** Extend MageLens beyond Magento through a separate Symfony-oriented repository for Sylius, OroCommerce, Shopware and PrestaShop. Extract reusable functionality into `MageLens/Core`, add Twig template coverage, and retain platform-specific integration in adapters. This page is a proposal; no platform or coverage capability described here is complete or qualified.

## Goals

- Run functional and end-to-end scenarios and collect useful PHP, JavaScript and template coverage for supported platform profiles.
- Share the collection, orchestration and reporting behavior that is truly platform-independent between Magento and the new repository.
- Keep installation, application integration and template-engine behavior specific to each platform where needed.
- Preserve the existing Magento user experience and coverage correctness during extraction.

## Current position

MageLens already runs Cypress or Playwright with PHP, JavaScript and Magento template coverage. The [coverage guide](https://github.com/MageLens/MageLens/blob/HEAD/docs/coverage.md) describes the current collection and report outputs. Magento paths, theme discovery, commands, fixtures and template instrumentation are examples of application-specific coupling. The exact extraction boundary must be established by auditing the current implementation; a name in the proposed architecture does not imply an existing package.

## Proposed architecture

| Component | Responsibility |
| --- | --- |
| `MageLens/Core` | Shared run lifecycle, runner integration, evidence and artifact contracts, reusable collection/reporting and source mapping where independent of a commerce platform |
| Existing MageLens repository | Magento and Mage-OS environment, installation, theme discovery, fixtures and PHTML integration; consume the shared core while maintaining existing workflows |
| Separate Symfony-oriented repository | Installation and execution entry points for the new platform profiles; consume the shared core and select the appropriate platform and template adapters |
| Platform adapters | Discover application roots, configuration, environment, fixture and cleanup behavior, supported versions and platform-specific coverage hooks |
| Template adapters | Map observed execution to original template sources for each supported engine; expose measurement and limitations explicitly |

`MageLens/Core` is the intended shared component name. Its repository, distribution format, package boundaries, versioning and release process must be decided after the audit; the current project contains components in multiple languages, so a single Composer package should not be assumed to distribute everything.

## Platform profiles

| Target | Planned investigation and integration |
| --- | --- |
| Sylius | Establish an installable reference profile, fixture setup, browser scenarios, source mapping and Twig coverage integration. |
| OroCommerce | Qualify the application setup, storefront scenarios, template overrides and collection lifecycle against a representative installation. |
| Shopware | Qualify its storefront and theme/build workflow, template extensions and cache behavior, and browser coverage collection. |
| PrestaShop | Investigate the Symfony and legacy parts of the application and the actual template engines used by each selected profile; design additional template support where Twig alone is insufficient. |

Choose supported versions and the first reference platform based on a short feasibility spike. Qualify each platform and version independently; use of Symfony components does not imply identical setup, storefronts or template engines. Do not claim support for a platform until its documented profile passes the acceptance criteria.

## Twig template coverage

1. Prototype runtime observation of executed Twig templates and map evidence to the original project files rather than only compiled PHP cache files. Define the measurement unit and eligible source scope before reporting percentages.
2. Investigate accurate mapping of executable Twig lines or other source points. If a collector can only establish that a template or block was rendered, report that narrower fact; do not label it line coverage.
3. Validate inheritance, blocks and overrides, includes, embeds, macros, conditionals, loops, components where applicable, multiple loaders and namespaced paths. Test both executed and unexecuted cases, and avoid attributing an overridden source to the wrong file.
4. Handle compiled-template caches, cache invalidation, source changes, repeated requests and concurrent execution. Preserve the original source files, associate evidence with the correct run and exclude warm-up activity.
5. Integrate the result with reports and source navigation while keeping Twig execution, PHP execution, JavaScript execution and DOM presence as distinct measurements. Record unsupported constructs and mapping uncertainty instead of presenting them as uncovered or covered.

PrestaShop and any other profile using a different template engine need separate investigation and an appropriate adapter; Twig support alone is not a promise of complete storefront template coverage.

## Delivery sequence

1. **Audit and design:** inventory existing modules, dependencies and Magento assumptions; define shared contracts, compatibility and a first platform profile. Capture baseline Magento coverage and commands before moving code.
2. **Extract the core:** move proven platform-independent pieces incrementally into `MageLens/Core`; adapt the existing Magento project to consume them. Keep platform-specific discovery, fixtures and instrumentation in the Magento integration.
3. **Prototype Twig coverage:** implement the smallest useful collector and evidence model on a representative application. Verify source mapping, cache behavior and measurement semantics before expanding.
4. **Create the new repository:** integrate the core, reference environment, platform adapter, runner and reports. Deliver a repeatable installation and representative functional and E2E suite for the first selected platform.
5. **Expand by profile:** add Sylius, OroCommerce, Shopware and PrestaShop iteratively, with platform-specific template support as needed. Publish a compatibility matrix backed by passing tests.
6. **Harden and document:** qualify supported hosts, runners, versions, diagnostics, upgrade paths and release compatibility. Extend the matrix only where evidence exists.

The order is proposed guidance, not a release schedule. The core extraction and initial Twig prototype may inform each other.

## Validation and acceptance criteria

- Existing Magento and Mage-OS workflows continue to install, run and produce equivalent coverage after extraction; the project's required regression and E2E checks pass against the final candidate.
- A clean installation of each claimed platform profile can run documented browser scenarios and generate fresh PHP, JavaScript and supported template evidence with source links to the original files.
- Controlled fixtures demonstrate executed and unexecuted template cases, including inheritance and overrides, and verify that source mapping and reported measurement units are correct.
- Cache reuse, source changes, failed or cancelled runs, cleanup and repeated or concurrent runs do not silently present stale or mixed evidence as a successful fresh result.
- Collection does not modify original project sources; warm-up activity is excluded, and missing or unsupported evidence is visible.
- Each claimed platform, version, host, runner and template engine has a documented, reproducible test profile and passing CI evidence. Unsupported combinations and template engines are identified explicitly.
- Core and integration releases have documented compatibility, dependency and upgrade guidance.

## Open decisions and dependencies

- First platform and representative storefront; supported application, PHP and framework versions.
- Repository name, ownership, distribution and versioning of the shared core and platform adapters.
- Which existing orchestration, runner, collection and reporting pieces can be extracted without Magento assumptions.
- Twig instrumentation method, coverage granularity, mapping for compiled caches and performance overhead.
- Engine-specific support beyond Twig, especially for PrestaShop profiles.
- Test environment, fixtures, browser-runner matrix, CI cost and platform-specific installation requirements.
- How this work consumes the evolving [combined report](Unified-Reports) and [machine-readable reports](Machine-readable-reports), without assuming those proposals are already implemented.
