[← Roadmap](Roadmap)

**Status: planned.** Add HTML5 markup validity auditing to pages exercised by MageLens E2E tests.

Investigate a validator and integration approach for both Cypress and Playwright. Cover server-rendered HTML and selected DOM states after interactions, reporting those inputs separately so validation can distinguish original markup from the browser's processed document.

The audit should identify issues such as invalid nesting, duplicate IDs and invalid attributes. Findings should include the page, test or captured state, severity and useful location details, with links to originating templates where reliable mapping is available. Present findings alongside the [combined report](Unified-Reports), while keeping markup validity separate from coverage percentages.

**Completion criteria:** document the validation scope and rules, verify detection with valid and invalid fixtures, produce actionable findings for both runners, and define configurable warning/failure behavior and explicit exclusions.

Investigation and implementation have not started.
