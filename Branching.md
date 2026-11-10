[← Roadmap](Roadmap)

**Status:** Research complete; prototype complete. Product integration and qualification remain in progress.

## Goal

Reuse shared test setup through application and browser checkpoints, reducing repeated execution while preserving MageLens's PHP, JavaScript and HTML/PHTML coverage. Restoring a checkpoint must preserve test isolation and trustworthy evidence about what actually executed.

## Recommended testing strategy

Use branching for isolated functional tests on pull requests. Reusing shared setup can reduce repeated execution and provide faster feedback to developers. This is the primary goal of branching; performance gains and coverage remain subject to qualification.

Run these tests in a disposable environment without internet access from the PHP container. Do not connect live ERP, shipping, tax or search providers. Mock their requests and responses using deterministic fake data, and keep any mock state isolated or reset between branches. Allow only the local services needed by the test environment.

Checkpoint restoration can rewind application state, including ID sequences, while external systems retain the effects of earlier branches. Sibling branches may therefore reuse an order or other identifier that an external service has already seen, causing collisions, misleading results or unintended side effects. Isolating and mocking integrations avoids depending on external state that the checkpoint cannot restore.

For release testing, use traditional linear end-to-end tests to exercise complete journeys and the relevant real integrations in an appropriate test environment. These tests complement the fast, mocked pull request suite: mocked responses do not verify actual provider behavior or integration contracts.

## Completed

- [x] Research checkpoint capture, restoration, shared-prefix planning and execution costs.
- [x] Build the prototype: a checkpoint engine, Playwright provider, Magento backend, automatic prefix planner and live execution dashboard.

These milestones establish feasibility, not complete application coverage or release qualification. The implementation is developed on the [branching integration branch](https://github.com/MageLens/MageLens/tree/branching). [PR #27](https://github.com/MageLens/MageLens/pull/27) refactors the runtime and dashboard and removes research harnesses and documentation from the code repository.

## Remaining work

- [ ] **Integrate application coverage.** Connect branching to the normal PHP, JavaScript and template preparation, collection and report pipeline. Preserve fresh run IDs, zero-hit baselines, warm-up separation, eligible unvisited files and publication checks. Attribute inherited checkpoint execution correctly without counting it as newly observed execution. Branching currently reports coverage as unsupported; removing the override that disabled PCOV does not complete this integration.

- [ ] **Qualify real Magento and Mage-OS journeys.** Exercise branching through the public commands with real storefront, checkout and Admin scenarios on Luma and Hyvä CSP. The branching CI job currently exercises a synthetic MariaDB/Chrome fixture and the dashboard, not a complete Magento branching journey. Compare branching and linear coverage inventories, covered/uncovered outcomes, source fingerprints, totals and measurement warnings; equal headline percentages are insufficient. The existing nine-case application matrix does not by itself establish branching qualification.

- [ ] **Implement Cypress branching.** The runner registry explicitly marks Cypress branching as unimplemented. Deliver a supported adapter using the pinned Chrome build and shared runner infrastructure, then verify the same journeys, isolation and coverage guarantees as Playwright.

- [ ] **Provide interrupted-run recovery.** Normal cleanup restores installation services and mounts. A killed process can leave a recovery marker and lock that block later runs, but there is no recovery command to consume that state. Implement recovery that verifies ownership, restores the original installation, preserves evidence when recovery fails and never removes an active run's lock or unrelated application data. Test termination during preparation, capture, restore and cleanup.

- [ ] **Support existing test-suite semantics.** Automatic execution currently accepts a restricted Playwright subset. Custom fixtures, hooks, imports and dynamic tests can require explicit adapters or be rejected. Define the supported contract, preserve test selection and lifecycle semantics, and provide actionable rejection or a qualified native execution path for unsupported cases. Do not silently omit tests or assertions.

- [ ] **Qualify browser checkpoint boundaries.** Restoration reloads the saved URL rather than restoring the DOM, JavaScript heap, timers or sessionStorage. Cookies, localStorage, IndexedDB and OPFS are handled separately. Multiple pages, active workers and WebSockets are restricted. Define safe boundaries, reject unsupported state before reuse and verify real application behavior across sibling restores.

- [ ] **Enforce application source integrity throughout execution.** Checkpoint checksums and initial test-source verification exist, but comprehensive application-source fingerprints and rechecks are missing. Read-only container mounts do not prevent host edits. Detect changes to application, theme, vendor, configuration and relevant static inputs; reject incompatible reuse and prevent invalid reports from being published. Preserve original source bytes and PHP line numbers.

- [ ] **Replace unqualified performance assumptions.** AUTO selection uses fixed costs from an HTTP fixture. Measure and qualify capture, restore, reset and execution costs against real Magento/Mage-OS workloads with coverage enabled. Version the estimates and their limits; verify that checkpoint selection produces useful savings without weakening correctness checks.

- [ ] **Evaluate initial timing calibration.** Measure a small representative test set, freeze calibration before prediction, and check whether it improves accuracy on separate tests.

- [ ] **Define and qualify deployment requirements.** Current execution requires a disposable installation, local database and file sessions, controlled writers, and working filesystem reflinks. Linux is the current development path; Windows and macOS branching are not qualified. Document supported configurations and storage setup, validate intended hosts directly, and retain explicit restrictions for unsupported services and state. Existing ordinary coverage support on a host does not establish branching support there.

## Completion criteria

Coverage integration and real application qualification are the first blockers. Complete the required CI matrix and branching-specific journeys against the final candidate, with no missing, skipped, canceled or incomplete required checks. Verify failure recovery, unchanged sources and complete same-theme coverage equality across the supported platforms, runners and hosts before claiming readiness. Focused unit, browser and provider tests support development but do not replace this gate.

Related work: [per-test full-stack coverage](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage), [coverage diagnostics for failed runs](Coverage-Diagnostics-for-Failed-Runs) and [telemetry and performance auditing](Telemetry-and-Performance).

Implementation gaps reviewed on 7 November 2026 against [commit 8d31f67](https://github.com/MageLens/MageLens/commit/8d31f67cd5ca8b06a9a519e49e144d962e95dbc1). No release date or completed production qualification is implied.
