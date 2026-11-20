[← Roadmap](Roadmap)

**Status: planned.** [MageLens](https://github.com/MageLens/MageLens) and [PHPLens](https://github.com/MageLens/PHPLens) will share platform-independent tooling through [Core](https://github.com/MageLens/Core). PHPLens currently delivers Shopware 6.7 installation and daily commands. Shopware coverage is planned. Sylius, OroCommerce and PrestaShop are future profiles.

## Goals

- Run functional and end-to-end scenarios and collect useful PHP, JavaScript and template coverage for supported platform profiles.
- Share the collection, orchestration and reporting behavior that is truly platform-independent between MageLens and PHPLens.
- Keep installation, application integration and template-engine behavior specific to each platform where needed.
- Preserve the existing Magento user experience and coverage correctness during extraction.

## Core extraction plan

| Order | What moves to Core | How we verify it |
| --- | --- | --- |
| 1 | Domain validation, Compose project-name selection and workflow locking | Both installers retain their defaults, saved database volumes and checkout ownership checks. |
| 2 | Pinned Chrome verification and runner results | Exercise the shared code in MageLens and the Shopware storefront and Administration checks. |
| 3 | Run IDs, PHP source and line verification, JavaScript zero-hit baselines and reporting | A real Shopware plugin records hit and unhit code. MageLens produces equivalent file-level results. |

Each project pins Core independently. Installation recipes, fixtures, asset discovery and template instrumentation stay with their respective integrations. Magento PHTML/XML and Shopware Twig supply their own evidence and measurement units.

## Platform profiles

| Target | Planned investigation and integration |
| --- | --- |
| Sylius | Establish an installable reference profile, fixture setup, browser scenarios, source mapping and Twig coverage integration. |
| OroCommerce | Qualify the application setup, storefront scenarios, template overrides and collection lifecycle against a representative installation. |
| Shopware | Qualify its storefront and theme/build workflow, template extensions and cache behavior, and browser coverage collection. |
| PrestaShop | Investigate the Symfony and legacy parts of the application and the actual template engines used by each selected profile; design additional template support where Twig alone is insufficient. |

Shopware 6.7 is the first installation profile. Use its storefront to qualify the first coverage integration. Qualify each platform and version independently; use of Symfony components does not imply identical setup, storefronts or template engines. Do not claim support for a platform until its documented profile passes the acceptance criteria.

## Twig template coverage

1. Prototype runtime observation of executed Twig templates and map evidence to the original project files rather than only compiled PHP cache files. Define the measurement unit and eligible source scope before reporting percentages.
2. Investigate accurate mapping of executable Twig lines or other source points. If a collector can only establish that a template or block was rendered, report that narrower fact; do not label it line coverage.
3. Validate inheritance, blocks and overrides, includes, embeds, macros, conditionals, loops, components where applicable, multiple loaders and namespaced paths. Test both executed and unexecuted cases, and avoid attributing an overridden source to the wrong file.
4. Handle compiled-template caches, cache invalidation, source changes, repeated requests and concurrent execution. Preserve the original source files, associate evidence with the correct run and exclude warm-up activity.
5. Integrate the result with reports and source navigation while keeping Twig execution, PHP execution, JavaScript execution and DOM presence as distinct measurements. Record unsupported constructs and mapping uncertainty instead of presenting them as uncovered or covered.

PrestaShop and any other profile using a different template engine need separate investigation and an appropriate adapter; Twig support alone is not a promise of complete storefront template coverage.

## Delivery sequence

1. Capture both installer baselines and MageLens coverage, then adopt each Core change through the existing commands in both projects.
2. Extend the working PHPLens installer with one Shopware coverage journey. Prototype Twig source mapping against that storefront.
3. Qualify further platform and template profiles individually and publish the combinations backed by passing tests.

## Validation and acceptance criteria

- Existing Magento and Mage-OS workflows continue to install, run and produce equivalent coverage after extraction; the project's required regression and E2E checks pass against the final candidate.
- A clean installation of each claimed platform profile can run documented browser scenarios and generate fresh PHP, JavaScript and supported template evidence with source links to the original files.
- Controlled fixtures demonstrate executed and unexecuted template cases, including inheritance and overrides, and verify that source mapping and reported measurement units are correct.
- Cache reuse, source changes, failed or cancelled runs, cleanup and repeated or concurrent runs do not silently present stale or mixed evidence as a successful fresh result.
- Collection does not modify original project sources; warm-up activity is excluded, and missing or unsupported evidence is visible.
- Each claimed platform, version, host, runner and template engine has a documented, reproducible test profile and passing CI evidence. Unsupported combinations and template engines are identified explicitly.
- Core and integration releases have documented compatibility, dependency and upgrade guidance.

## Open decisions and dependencies

- Supported application and PHP versions for each additional profile.
- Core distribution and version compatibility across Bash, Node and PHP.
- Twig instrumentation method, coverage granularity, mapping for compiled caches and performance overhead.
- Engine-specific support beyond Twig, especially for PrestaShop profiles.
- Test environment, fixtures, browser-runner matrix, CI cost and platform-specific installation requirements.
- How this work consumes the evolving [combined report](Unified-Reports) and [machine-readable reports](Machine-readable-reports), without assuming those proposals are already implemented.
