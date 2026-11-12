[← Roadmap](Roadmap)

**Status: planned; investigation complete.** Add a fourth coverage report showing how XML configuration declarations contribute to observed application behavior in Magento Open Source and Mage-OS. The investigation establishes a proposed approach, not an implemented collector or a performance result.

## Intended outcome

Inventory XML in the selected application scope and report usage of meaningful declarations, such as plugins, observers, DI bindings, layout instructions and schema elements. Show original source locations, effective origins and overrides, and the evidence associated with each declaration. Link the proposed `coverage/xml/index.html` from the coverage overview.

A declaration's state and evidence must remain distinct: an active declaration may be unobserved; a disabled or overridden one is still visible. Reading or merging XML is weaker evidence than applying or invoking a declaration, and a passing test does not establish that the behavior was asserted. Unsupported files, ambiguous mappings and uncollected phases must be identified as **unmeasured**, not counted as covered or uncovered. Percentages must disclose their supported denominator.

Inventory every XML file in scope, including custom files, but do not promise precise semantic coverage for arbitrary third-party XML. Each configuration family needs an adapter with a defined unit and evidence rule. Use installed files and dependencies to determine scope; classify files by their reader, location, root and schema rather than a filename allowlist.

## Proposed delivery

1. **Inventory and provenance.** Discover XML, preserve original source locations and build stable declaration IDs. Reconstruct effective configuration using the platform's actual merge and conversion rules, including out-of-scope providers that can override in-scope declarations. Track module order, area, store, theme, source signatures, compiled metadata and relevant overrides. Detect stale or ambiguous mappings, including configuration changes during tests.
2. **Prove the core collectors.** Start with plugins, observers, DI and extension attributes. Record actual calls or consumption at version-checked hook points, distinguishing registrations that share PHP classes. Verify equivalent semantic results with warm and cold caches and with developer and compiled DI. Instrument disposable runtime copies; preserve original application and vendor files and exclude collector code from application coverage.
3. **Expand by configuration family.** Add adapters for routes and API mappings, layout and UI components, configuration paths, ACL and menus, and other supported families. Each adapter must distinguish selection, application and execution where applicable. Keep unknown and unsupported XML visible without granting credit for loading it.
4. **Collect setup and background work separately.** Add explicit CLI and worker collection for schema setup, cron, queues and indexers. For declarative schema, distinguish interpretation, comparison, planned and applied DDL, and assertions; test fresh installs, upgrades and idempotent reruns in isolation. Correlate individual jobs or messages rather than attributing shared worker activity to a browser test.
5. **Integrate reporting and validation.** Reuse existing scope and run controls, prepare zero-hit metadata before warm-up, and collect current-run evidence afterward. Add optional test/attempt correlation for Cypress and Playwright. Publish only after run and manifest identities, record completeness, unchanged sources and successful tests are verified; preserve cleanup on failure or interruption. Present runtime, setup and lifecycle evidence separately, with filters and source drill-down.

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

## Completion criteria

- Eligible unvisited declarations remain visible at zero when their collector works; unsupported, uncollected and stale or ambiguous results remain visibly unmeasured. Disabled and overridden declarations retain their state and origins.
- Adversarial fixtures verify attribution for shared implementations, overrides, disabled registrations, bypassed plugin chains, virtual types, extension attributes, cached configuration and unvisited layout/UI instructions. Fresh and warm caches produce equivalent semantic usage for the same configuration.
- Isolated setup and background scenarios distinguish planned work from execution, including dry runs, failed operations, undelivered messages and unexecuted jobs. Unknown XML and collector failures cannot silently inflate results.
- Both platforms, all three storefront profiles and both runners pass the full integration suite and extended twelve-combination isolated E2E matrix; source integrity, run isolation, cleanup and report publication checks remain intact.
- Paired benchmarks measure incremental server latency, suite time, CPU, memory, preparation, evidence volume and report generation across warm and cold caches, reused metadata, DI modes and workers. Evaluate an initial target of at most 5% additional warm-run suite time and p95 server time; this target is proposed, not measured.

The initial prototype remains partial until the supported families have functioning evidence contracts and the required accuracy and performance checks pass. Coordinate report presentation with [one combined report by directory](Unified-Reports) and benchmarking with [telemetry and performance auditing](Telemetry-and-Performance).

Investigation baseline: Magento Open Source 2.4.8-p5 and Mage-OS 2.3.0, reviewed on 28 October 2026. Source inspection identified candidate hooks and merge behavior; no collector, runtime benchmark or E2E validation was performed.

## Related coverage evidence work

This remains an OSS initiative. [Per-test full-stack coverage](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) should associate supported observed XML usage with the originating test and attempt, including request or process context. Preserve the distinctions between a declaration existing and being effective, configuration being loaded and behavior being invoked, and setup work being planned and applied. Unsupported or ambiguous attribution must remain explicit.

[CLI and background process coverage](CLI-and-Background-Process-Coverage) supplies the shared process boundaries and job/message correlation for the setup and background phase above. It does not replace the XML-family evidence contracts. Expose these relationships through the [SQLite report](Machine-readable-reports). [Failed-run diagnostics](Coverage-Diagnostics-for-Failed-Runs) may retain available, clearly labelled observations separately from successful report publication; the existing completeness and success gates remain intact.

