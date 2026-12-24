<!-- Copyright (c)  MageLens -->

[← Roadmap](Roadmap)

**Implemented for captured HTML source.** In Cypress, call `cy.mageLensValidateHtml()`. In Playwright, call the `mageLensValidateHtml(page)` fixture. Both fetch the current URL with the test session and validate its HTML after the suite finishes. Open **Reports → HTML validation** for page, test, rule and response location. The capture request also contributes PHP and XML runtime evidence. [Usage and report details](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#html-validation)

In the [Blog demo](Home#try-the-demo-in-one-command), open the audit for the article with a duplicate attribute. The finding points to the captured response line and column. The browser may have repaired the markup by the time you inspect the DOM. Findings are advisory and do not fail the test or coverage run.

## Remaining work

Investigate capturing selected DOM states after interactions and reporting them separately from server-rendered source. The existing audit uses the original HTML response.

The audit should identify issues such as invalid nesting, duplicate IDs and invalid attributes. Findings should include the page, test or captured state, severity and useful location details, with links to originating templates where reliable mapping is available. Present findings alongside the [combined report](Unified-Reports), while keeping markup validity separate from coverage percentages.

**Completion criteria:** document the validation scope and rules, verify detection with valid and invalid fixtures, produce actionable findings for both runners, and define configurable warning/failure behavior and explicit exclusions.
