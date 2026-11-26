[← Roadmap](Roadmap)

**🔵 Planned**

Unified Report will give every HTML coverage report the look and feel of the existing PHP report (`coverage/php/index.html`). A reader who knows how to find an uncovered PHP line should be able to follow the same steps to find an uncovered JavaScript statement, XML declaration or template expression.

## Shared package

MageLens and PHPLens will use **Unified Report** from its own top-level directory, `unified-report/`, in MageLens Core. Each collector will supply file paths, coverage counts and units, source annotations, and warnings through an adapter. The package will render the report index, file listings and annotated source views. Implementation is tracked in [MageLens/Core#1](https://github.com/MageLens/Core/issues/1).

## What readers will see

- PHP, JavaScript, XML and template reports will use the same navigation, layout and coverage indicators. Template reports will use the same renderer for PHTML and Twig wherever coverage data is available.
- Each view will label what its collector measured. For example, a JavaScript file will show statement coverage, while an XML file will identify declarations with observed effects. Collector warnings will stay visible alongside the affected source.
- Readers will be able to choose a light or dark theme and keep that choice as they move between reports. Navigation, source highlighting and theme controls will work when the generated report is opened offline.

The related [One combined report by directory](Unified-Reports) initiative will group coverage from multiple collectors under a shared source tree. Unified Report supplies the common presentation for browsing those results.