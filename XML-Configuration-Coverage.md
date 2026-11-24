[← Wiki home](Home) · [Roadmap](Roadmap)

This report requires **MageLens 1.10.0 or later** and supports Magento Open Source and Mage-OS. [Check the latest release](https://github.com/MageLens/MageLens/releases/latest). [Browse the demo’s XML source tree](https://magelens-coverage-demo.vitaliyboykostarkon.chatgpt.site/xml/index.html) or see the [coverage guide](https://github.com/MageLens/MageLens/blob/HEAD/docs/coverage.md#xml-configuration-coverage).

## Open the report

On an existing installation, check `.runtime/install-profile` and rerun `./install.sh` with the same platform, theme and runner flags to install the collector. Run `./bin/run-coverage`, open the URL printed on success, and choose **XML configuration lines**. The local entry point is `coverage/xml/index.html`. For production-mode DI coverage, first run `./bin/deploy-production` to record the compiled configuration's origins.

Browse to an original XML file and open **Declaration details**. A measured line is covered when at least one declaration on it produced a recorded effect. Amber means a line contains both covered and missed declarations. Unsupported lines and ambiguous origins are marked unmeasured and excluded from the percentage. An eligible declaration with no observed effect stays uncovered. The report also gives declaration-level totals, including a separate layout breakdown. Loading or merging a file alone earns no coverage.

## What MageLens measures

| XML source | Evidence recorded during a test |
| --- | --- |
| `config.xml` and Admin `system.xml` | A scoped read consumes an effective default, website or store value. An Admin configuration field earns credit when Magento renders it. |
| `events.xml` | Magento enters the registered observer's `execute()` method. The source registration and configuration area identify the observer even when several registrations use the same PHP class. |
| `di.xml` | Before, around and after plugin callbacks reached, preferences selected, virtual types used, constructor arguments applied and configured object lifetimes used. The report retains area and source attribution. |
| Layout and page layout XML | Magento applies a supported instruction or renders its result. For example, block creation, block HTML rendering, template selection and successful template execution have distinct evidence. Handles, moves, removals, containers, arguments and page configuration have their own rules. [Layout inventory](https://github.com/MageLens/MageLens/blob/HEAD/tests/layout-xml-inventory.md) |
| Standalone Admin UI components | Native creation, preparation, data-provider execution and configuration delivery for supported fields, columns and data sources. Browser evidence distinguishes bound markup, a button action and an AJAX grid reload. |
| `routes.xml` and `webapi.xml` | Storefront/Admin route and module selection, controller entry, and synchronous REST route selection, permission decision and service entry. SOAP, bulk/async REST and GraphQL routing are outside this adapter. |
| `acl.xml` and `menu.xml` | Magento checks an ACL resource or renders a menu entry. Following that entry requires browser navigation tied to its link and destination response. |
| `crontab.xml` | Evaluation of a literal schedule, handler entry, and successful or failed completion are separate observations. A directly invoked job can exercise the handler without evaluating the XML schedule. |

Open the declaration details for area-specific outcomes, overrides, cache-only evidence and unsupported effects. Warm-up contributes zero hits. Supported observer and DI registrations can be measured in a GraphQL request even though GraphQL routing itself is outside the routing adapter. The [coverage guide](https://github.com/MageLens/MageLens/blob/HEAD/docs/coverage.md#xml-configuration-coverage) describes the individual evidence rules.

## Proposed delivery

Additional configuration families need a defined measurement unit and a runtime observation that can be traced to the original declaration. Extension attributes, declarative schema, queues and indexers remain areas for further work. For schema changes, track interpretation, comparison, planned DDL and applied DDL separately. Broader worker support requires correlation to the individual job or message and explicit treatment of ambiguous or uncollected work.

## Unused settings detector

**Status: planned; requires investigation.** Extend configuration coverage to identify potentially unused settings from Magento's `core_config_data`, module `etc/config.xml` defaults, and deployment configuration in `app/etc/config.php` and `app/etc/env.php`.

- Inventory configuration paths and their origins, scopes, overrides and effective values according to Magento's precedence and inheritance rules. Account for disabled or removed modules and settings whose consumers are missing where they can be identified reliably.
- Collect evidence of configuration reads during the selected test runs, including supported web, CLI and background processes. Distinguish a path that was observed from one that was not observed in the measured scenarios; loading or merging an entire configuration file alone is not evidence that every setting was used.
- Report potentially unused, overridden, unknown and unmeasured settings separately, with the path, source, scope, evidence and reason. Dynamic paths, cached reads, incomplete collection, environment-specific and infrequently used features must not be presented as proof that a setting is safe to remove.
- Protect sensitive configuration: do not include secret values in reports, logs or exported artifacts. The detector is advisory and must never automatically modify or delete configuration. Validate the approach with scoped overrides, warm and cold caches, dynamic paths and incomplete runs before drawing conclusions.

## Unused database triggers detector

**Status: planned; requires investigation.** Identify potentially unused database triggers, including triggers left behind by removed extensions, and provide evidence to help developers review them.

- Inventory triggers in the test database with their schema, table, name, event, timing and definition; identify their likely origin where reliable. Include Magento-managed triggers such as materialized-view indexer triggers, as well as custom and third-party triggers.
- Investigate database-version-specific methods to observe individual trigger execution during selected web, CLI and background test scenarios. Validate accuracy, required privileges, overhead and isolation before choosing a collection method. Executing a statement against a table is not by itself proof that a trigger fired.
- Report observed triggers, triggers not observed in the measured scenarios, and unmeasured or ambiguous triggers separately, with the evidence and collection limitations. Account for triggers created or dropped during setup, reindexing or mode changes. A trigger not observed during tests may still be required in production or for infrequent operations.
- Keep detection advisory: never alter or remove triggers automatically. Validate with fired and unfired triggers, multiple triggers on a table, transaction rollback, indexer mode changes and incomplete collection.

## Validation for future adapters

Each adapter needs fixtures for eligible but unvisited declarations, shared implementations, overrides, caches and ambiguous origins. Setup and background adapters also need isolated runs for dry runs, failures and unfinished work. Validate current platform and runner combinations and measure incremental latency, suite time, memory and report size before making performance claims.

The original feasibility study reviewed Magento Open Source 2.4.8-p5 and Mage-OS 2.3.0 on 28 October 2026. It proposed measuring whether warm suite time and p95 server time remain within 5% of the baseline.

## Related work

- [Per-test attribution](Per‐Test-Full‐Stack-Coverage) associates observed XML declarations with the attempt of their collected PHP request or CLI command.
- [CLI and background process coverage](CLI-and-Background-Process-Coverage) tracks extensions for additional process boundaries and job or message correlation.
- [Combined directory view](Unified-Reports), [machine-readable reports](Machine-readable-reports) and [telemetry](Telemetry-and-Performance) track further reporting and benchmarking work.
