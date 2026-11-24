[← Roadmap](Roadmap)

**Status** 🔵 Planned

Show which Magento transactional email templates an E2E run actually rendered. For example, if two store views use different order confirmation templates, the report should show which version each checkout exercised.

## Template sources

| Source | What to inventory | How to identify it in the report |
| --- | --- | --- |
| Filesystem | Email templates supplied by modules and overrides supplied by themes | Template identifier and resolved project-relative file path |
| Database | Custom templates saved through Magento Admin in the `email_template` table | Database template ID and template code from the tested installation |

Keep both inventories visible. A merchant can create a database template from a filesystem default and then customize it. Each is a distinct source, even when their contents match.

## What counts as coverage

Count a template as covered when Magento renders that source during the measured run. Record the store view and the resolved source so reviewers can see which override or fallback Magento used. If an email includes a header or footer template, track each included source when it renders.

Report coverage at template level, with rendered and eligible totals for each source type. A hit establishes that the template rendered. Delivery and assertions about the message contents require separate evidence. For emails processed asynchronously, record the hit when the background process renders the template. Mark gaps in background collection as unmeasured. See [CLI and background process coverage](CLI-and-Background-Process-Coverage).

## Acceptance criteria

- Run the same order confirmation scenario in two store views. Configure one to use a filesystem template and the other to use an Admin-created database template. Running each scenario alone credits only its resolved source. Running both credits both.
- Exercise a theme override and a fallback to the module default. Each run identifies the file Magento rendered.
- Include an unused file and an unused database template. Both appear with zero hits in a fully measured run. Merely discovering, configuring or loading a template earns no hit.
- Queue an email and process it in a separate step. The report credits the render only when the measured worker executes it.
- Identify database templates in the published report without exporting template bodies, rendered messages, recipient addresses or customer data.
