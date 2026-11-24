**Status: Planned.** This page describes future work; CSS/LESS coverage is not claimed as implemented.

## Goal

Add optional stylesheet usage coverage for **Luma and Hyvä**, helping developers see which styles their browser tests exercise and where scenarios may be missing. Collection must be explicitly enabled and remain disabled by default.

## Theme scope

| Theme | Coverage target | Source mapping |
| --- | --- | --- |
| Luma | CSS generated from theme and module LESS, including inherited styles and overrides | Map observed generated CSS ranges back to original `.less` sources where valid source maps are available |
| Hyvä | Generated Tailwind CSS and custom CSS used by the storefront | Report generated CSS usage; map back to authored CSS where reliable mappings exist |

Hyvä uses [Tailwind CSS](https://docs.hyva.io/hyva-themes/working-with-tailwindcss/), so its coverage must not assume a LESS pipeline. Generated utility usage does not by itself prove coverage of a particular template or Tailwind configuration line.

## Proposed behavior

- Provide an explicit opt-in collection option; finalize its name during implementation. Ordinary runs must avoid CSS collection and its additional storage and reporting work.
- Capture browser-observed stylesheet usage across navigations and exercised UI states, including responsive layouts and dynamically loaded styles.
- Support Cypress and Playwright where their browser integrations allow reliable collection. Publish a runner/browser compatibility matrix and mark unsupported combinations explicitly.
- Preserve generated asset identity and source/build identity. Show unmapped CSS separately when source maps are absent, stale or ambiguous; never invent LESS source coverage.
- Report stylesheet totals and used/unused ranges with a documented denominator and measurement unit. Keep generated CSS measurements distinct from mapped source evidence and from PHP, JavaScript, template and XML metrics.
- Integrate CSS results into the coverage dashboard and the planned combined directory report. Optional machine-readable exports should reuse the same evidence.
- Reuse test/attempt identity from per-test coverage where supported, keeping shared or unattributed evidence explicit.

## Interpretation and limits

“Unused” means **not observed as used in the recorded scenarios, viewports and browser states**. It is not proof that the style is dead or safe to delete. A matched rule is not proof that an assertion verified its appearance; visual correctness still needs appropriate assertions or visual testing.

Define how media queries, pseudo-classes, pseudo-elements, animations, inline styles, external stylesheets and generated rules are handled. Document exclusions and unsupported cases. LESS variables and mixins are compile-time constructs and must not be presented as independently executed browser code.

## Performance

Benchmark enabled and disabled collection on representative Luma and Hyvä workloads. Record test runtime, report finalization time, peak memory and output size. Include navigation-heavy and responsive scenarios, avoid repeatedly storing identical stylesheets, and keep memory bounded.

## Acceptance criteria

- [ ] Opt-in behavior is documented and ordinary runs retain existing coverage results and behavior.
- [ ] Representative Luma and Hyvä tests identify known used and unobserved CSS ranges.
- [ ] Valid Luma source maps resolve representative rules to original LESS; missing or invalid mappings are explicit.
- [ ] Hyvä generated utilities and custom CSS are reported without claiming unsupported template/source attribution.
- [ ] Navigation, dynamic styles, responsive states, retries and parallel tests are covered where supported.
- [ ] Runner/browser support, collection status, denominators and limitations are documented.
- [ ] Reports preserve collector-specific semantics and source identity.
- [ ] Repeatable performance results are published before release.

## Related roadmap items

- [One combined report by directory](Unified-Reports)
- [Per-Test Full-Stack Coverage](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage)
- [Machine readable reports](Machine-readable-reports)
- [Telemetry and performance auditing](Telemetry-and-Performance)

[Back to Roadmap](Roadmap)
