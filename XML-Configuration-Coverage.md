<!-- Copyright (c)  MageLens -->

[← Wiki home](Home) · [Roadmap](Roadmap)

This report requires **MageLens 1.10.0 or later** and supports Magento Open Source and Mage-OS. [Check the latest release](https://github.com/MageLens/MageLens/releases/latest). [Explore the live demo reports](https://magelens.github.io/MageLens/) or see the [coverage guide](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#xml-configuration-coverage).

## Open the report

Follow the [upgrade steps](Home#upgrade-an-existing-installation) if you still need to rebuild the PHP collector. From the installation directory (`compose/` in a Git checkout), run `./bin/run-coverage` and open the printed URL or `coverage/index.html`. Choose **By language** and follow the XML report link for declaration details. The native report is in `coverage/xml/index.html`. Choose **By directory** to see XML alongside module code or **By test** to check one attempt. In [Fast mode](CI-and-Debug-Modes), run `./bin/deploy-production` after code changes to refresh the compiled DI configuration and its source information.

Browse to an original XML file and open **Declaration details**. A measured line is covered when at least one declaration on it produced a recorded effect. Amber means a line contains both covered and missed declarations. Unsupported lines and ambiguous origins are marked unmeasured and excluded from the percentage. An eligible declaration with no observed effect stays uncovered. The report also gives declaration-level totals, including a separate layout breakdown. Loading or merging a file alone earns no coverage.

## What MageLens measures

The dots describe which capabilities MageLens implements. The colors in an individual run’s report describe what that run exercised.

| Status in 1.12.1 | XML source or capability | What you can measure |
| --- | --- | --- |
| 🟢 Implemented | `config.xml` | Reads of effective default, website and store values that can be traced to their XML source. |
| 🟢 Implemented | Admin `system.xml` | Configuration fields Magento renders when a test opens the corresponding Admin settings page. |
| 🟢 Implemented | `events.xml` | Entry into a registered observer’s `execute()` method, attributed to its registration and area. |
| 🟢 Implemented | `di.xml` | Plugin callbacks reached, preferences selected, virtual types constructed, constructor arguments applied and configured object lifetimes used. Production DI requires compiled provenance. |
| 🟢 Implemented | Layout and page layout XML | Supported handles, blocks, containers, moves, removals, arguments and page configuration for the active theme, including Admin. Unrelated getter calls earn no credit. Block creation, HTML rendering and template execution have separate evidence. [Declaration-level limits](https://github.com/MageLens/MageLens/blob/v1.12.1/tests/layout-xml-inventory.md) |
| 🟢 Implemented | Standalone Admin UI component XML | Native creation and preparation, data-provider execution and configuration delivery for supported fields, columns and data sources. The browser records rendering, actions and grid reloads separately. |
| 🟢 Implemented | Storefront and Admin `routes.xml` | Native route and module selection, followed separately by entry into the selected controller. |
| 🟡 Partial | API routing in `webapi.xml` | Synchronous REST route selection, permission decisions and service entry, including calls through generated interceptors in production mode. SOAP, asynchronous and bulk REST are outside the current collector. GraphQL routing is also unmeasured. |
| 🟢 Implemented | `acl.xml` and `menu.xml` | Native ACL checks and menu entries rendered or followed. Navigation is linked to the emitted menu item and destination response. |
| 🟢 Implemented | `crontab.xml` | Schedule evaluation through a literal `<schedule>` or a resolved `<config_path>`, handler entry and completion. A configuration read alone earns no schedule credit. Running a job directly can exercise its handler independently. |
| 🟡 Partial | Background process coverage | Explicit Magento CLI tests and supported cron effects are measured. Per-message queue attribution and indexer-worker XML usage remain planned. |
| 🔵 Planned | `extension_attributes.xml` | Runtime consumption of extension-attribute declarations. |
| 🔵 Planned | Declarative schema (`db_schema.xml`) | Distinguish schema interpretation, comparison, planned DDL and applied DDL during setup or upgrade. |
| 🔵 Planned | Queue and indexer XML | Attribute a message processed or an indexer run to its source declarations. |
| 🔵 Planned | [Unused settings detector](#unused-settings-detector) | Find potentially unused configuration across module defaults, database values and deployment configuration. |
| 🔵 Planned | [Unused database triggers detector](#unused-database-triggers-detector) | Inventory triggers and investigate which ones fire during measured scenarios. |

Open the declaration details for area-specific outcomes, overrides, cache-only evidence and unsupported effects. Warm-up contributes zero hits. Supported observer and DI registrations can be measured in a GraphQL request even though GraphQL routing itself is outside the routing adapter. The [coverage guide](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#xml-configuration-coverage) describes the individual evidence rules.

If a test changes a setting, [restore the original override](Coverage-Diagnostics-for-Failed-Runs#when-tests-change-configuration) before the suite ends. A read served by a database override earns no credit for the XML default, even if the two values match.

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
- [Browse XML by directory](Unified-Reports), [query collected observations in SQLite](Machine-readable-reports) or [measure the reporting stages](Telemetry-and-Performance).