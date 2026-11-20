> **Status: Planned.** This page describes proposed work; configuration and implementation details remain subject to validation.

## Goal

Decouple Hyvä and Luma template and JavaScript coverage so each storefront can be instrumented, tested and reported independently. Keep reusable collection and reporting logic shared while isolating theme-specific behavior.

## Proposed scope

- Separate Hyvä-specific and Luma-specific template discovery, instrumentation and JavaScript handling behind clear integration boundaries.
- Resolve the selected storefront's effective template and JavaScript scope, including theme inheritance, overrides and shared module assets. Do not classify files by package name alone.
- Keep unrelated assets from the other storefront out of that scope and its coverage denominator. Eligible but unexecuted files within the selected scope must still appear as uncovered.
- Preserve distinct template and JavaScript metrics: rendering a template is not proof that its embedded JavaScript executed.
- Retain source attribution for inline JavaScript and standalone files, with explicit limitations for unsupported mapping.
- Support installations using both storefronts by identifying the store/theme context of each run. Keep results separate by default; any combined view must retain that context and avoid double counting shared sources.

## Implementation approach

1. Inventory the current shared and theme-specific paths in template and JavaScript collection.
2. Define a common integration contract for scope resolution, instrumentation, collection and source mapping, with separate Hyvä and Luma implementations where needed.
3. Record the effective storefront and coverage scope in run metadata and carry it through reports.
4. Validate both integrations with Cypress and Playwright, including custom child themes, overrides and shared sources.

Avoid initializing or scanning the unused storefront's integration. Measure instrumentation time, run time and report size before and after the split; preserve coverage correctness and source restoration.

## Acceptance criteria

- [ ] Hyvä and Luma template and JavaScript coverage can run independently without requiring the other storefront's integration.
- [ ] Each report identifies its storefront context and uses the correct eligible source scope and denominator.
- [ ] Unrelated theme assets are excluded, while eligible unexecuted sources remain visible as uncovered.
- [ ] Template rendering and JavaScript execution remain separate measurements, including JavaScript embedded in templates.
- [ ] Theme inheritance, overrides, shared sources and mixed-storefront installations have regression coverage.
- [ ] Cypress and Playwright produce equivalent results for equivalent deterministic scenarios on each supported storefront.
- [ ] Source preservation, cleanup and stale/incomplete-result checks remain intact, with measured performance impact documented.

## Related roadmap items

- [Roadmap](Roadmap)
- [One combined report by directory](Unified-Reports)
- [Optional Less CSS Coverage](Optional-Less-CSS-Coverage)
- [CI and Debug modes](CI-and-Debug-Modes)
