[← Roadmap](Roadmap)

**Status: planned.** Create a code representation of installed EAV attributes, then measure how those attributes are used during MageLens scenarios. The representation and collector are proposals; their feasibility and accuracy still need investigation.

## Intended outcome

EAV attributes can be created in the Admin or by setup code, and their effective definitions are stored in the application database. Some do have corresponding setup code, but that code alone does not describe every attribute currently installed. [Adobe's EAV documentation](https://developer.adobe.com/commerce/php/development/components/attributes) describes both merchant-created and programmatically created attributes.

Generate a deterministic, readable code representation from an inventory of the installed EAV metadata. Each represented attribute should have a stable identity based on entity type and attribute code, with relevant definition, scope and attribute-set information. This provides a reviewable baseline and a mapping for usage evidence, including for attributes without a source file. Record known setup-code origins where reliable, but do not invent ownership or source locations for database-created attributes.

Then report attribute usage as a separate coverage dimension, with links to the generated representation and observed scenarios. The generated code is a representation of metadata, not application source and not itself evidence of execution. Keep EAV attributes distinct from XML-defined extension attributes covered by the [XML roadmap](XML-Configuration-Coverage).

## Proposed delivery

1. **Investigate and define scope.** Identify supported EAV entity types and attribute sources on both platforms, including system, custom and static attributes. Define how attribute sets, store/website scope, options and metadata affect identity and reporting. Establish an explicit selection mechanism and expose excluded or unsupported entities.
2. **Generate the representation.** Read effective installed metadata without changing it; create deterministic, safely escaped code and a machine-readable manifest in a disposable output location. Include stable identities, relevant metadata and source/snapshot signatures. Decide the code format and whether users may export or version it. Avoid copying entity values or sensitive data; document what metadata the artifact contains. Regeneration should show additions, removals and changed definitions clearly.
3. **Define and collect usage evidence.** Investigate version-checked hook points and adapters for attribute reads, writes, filtering, rendering and API input/output. Record each kind separately: loading metadata or selecting a collection of attributes does not prove that each value was used, and reading a value does not prove it was rendered or asserted. Account for static attributes, caching, bulk operations, store fallback and custom access paths. Mark unsupported or ambiguous paths unmeasured.
4. **Integrate the report.** Map current-run observations to the generated attribute identities, with entity type, scope and request/test context where available. Show eligible unobserved attributes at zero only when the relevant collector functions; disclose unsupported paths, exclusions and the denominator. Keep the representation, snapshot and run identities matched; detect attribute changes during collection instead of attributing evidence to stale metadata.
5. **Validate and measure cost.** Add isolated fixtures and scenarios for catalog and customer attributes and expand to other supported entities. Compare warm and cold caches, and benchmark generation and collection overhead. Reuse MageLens run authorization, zero-hit baselines, source integrity checks and cleanup; exclude warm-up activity.

## Completion criteria

- Generated code and manifest represent the selected installed attributes consistently across repeated runs, distinguish identical codes on different entity types, and reflect metadata changes without exposing entity values. The generation format and export behavior are documented.
- Fixtures cover Admin-created and setup-created attributes, static and dynamic storage, different entity types and scopes, unvisited attributes, null and missing values, bulk reads, filters, writes, rendering, API responses and attribute changes during a run. Each supported evidence type has positive and negative cases.
- Read, write, filter, render and API evidence remain distinct. Unsupported paths and stale or incomplete snapshots are visibly unmeasured; generating or loading a representation never grants coverage. Scenario assertions are claimed only when explicitly recorded.
- Both platforms, three storefront profiles and both runners pass the relevant integration tests and the extended twelve-combination isolated E2E matrix, including run isolation, unchanged source and failure cleanup. Performance measurements and supported scope are published with the results.

Coordinate the representation and report with [one combined report by directory](Unified-Reports), and share evidence and run controls with [XML configuration coverage](XML-Configuration-Coverage). Open decisions include the representation language, snapshot storage, attribute scope, collector hooks, handling changes during a run and how to present database-owned attributes in a source-oriented report. No implementation, end-to-end validation or benchmark has yet been completed for this proposal.

## Related coverage evidence work

This remains an OSS initiative. Use [per-test full-stack coverage](https://github.com/MageLens/MageLens/wiki/Per%E2%80%90Test-Full%E2%80%90Stack-Coverage) to associate future observed usage with tests and separate attempts wherever the EAV collector supports reliable correlation, and expose it through the [SQLite report](Machine-readable-reports). [CLI/background collection](CLI-and-Background-Process-Coverage) can supply process context for non-HTTP usage; unsupported or unattributed paths remain explicit.

Keep metadata loading separate from attribute reads, writes, filtering, rendering and API emission. Test attribution does not turn metadata access into value usage or prove an assertion. [Failed-run diagnostics](Coverage-Diagnostics-for-Failed-Runs) may retain available observations with matching metadata snapshots and explicit completeness, without treating partial evidence as a successful report. The existing representation, evidence rules and completion criteria above remain required.

