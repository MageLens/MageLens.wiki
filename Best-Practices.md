These practices keep MageLens scenarios reliable, fast and useful as executable documentation. They apply to Cypress and Playwright; the selector guidance also applies to application JavaScript in general.

## 1. Use stable IDs and attributes for behavior

Prefer stable, meaningful IDs and dedicated attributes such as `data-action` or `data-testid` when locating elements. Avoid CSS classes as JavaScript hooks or test selectors: a styling change should not break application behavior or a customer journey test.

For example, select `#checkout-submit` or `[data-action="place-order"]` instead of `.btn.primary.large`. Keep these identifiers stable across visual redesigns and put repeated selectors in shared helpers.

## 2. Install from scratch and keep the database tiny

Build the test environment from a fresh installation. Avoid both full database dumps and shortened production dumps as the foundation of the suite.

Keep seed definitions in version-controlled files and create only the records each scenario needs through fixtures and setup helpers. Make the initial state explicit and reproducible, including the configuration and relationships the scenario relies on. A small database makes setup, lookups and debugging easier and avoids hidden dependencies on historical store data.

## 3. Reuse fixtures by hashing their defining attributes

Looking up an existing fixture is usually cheaper than creating it again. Products are a common example, but the same pattern applies to customers, categories, rules and other test objects.

Normalize the expected fixture attributes, serialize them in a stable order, and hash that definition to obtain a repeatable lookup key. Include every value that changes the required behavior, such as product type, attribute set, website scope, price, stock and options. Hash the expected baseline, not whatever state a previous test left behind.

| Fixture contract | Preparation pattern |
| --- | --- |
| Immutable: tests do not change the object | **Find or create.** Find the fixture by its definition hash, verify that it matches, and reuse it; create it if missing. |
| Mutable: tests may change the object | **Find and reset, or create.** Mark the fixture definition explicitly as mutable. Find it by its definition hash and restore the declared baseline before the scenario, or create it if missing. |

Treat the mutable marker as metadata in your fixture helpers. Reset all state the scenario depends on, including relevant relationships, rather than just the primary record. If an object cannot be reset safely, create a fresh one.

Reuse must preserve test independence: a scenario must work on its own and must not depend on a previous test. Give parallel workers separate namespaces for mutable fixtures so one test cannot reset another test's object.

## 4. Write tests as documentation

Make the acceptance tests the source of truth for the behavior they specify. Use descriptive scenario names, explicit preconditions, meaningful actions and clear assertions so a reader can understand the customer outcome without reading a second document.

When behavior changes, update its executable scenario. Minimize prose that merely repeats what the tests already describe; retain documentation that explains setup, architecture or decisions the scenarios cannot express.

## 5. Prioritize customer journeys and acceptance criteria

Aim to cover **100% of the agreed customer journeys and acceptance criteria**, including important failure paths and acceptance behavior. Do not chase 100% code coverage as an end in itself.

Use coverage to discover behavior that the suite may have missed. A high percentage is useful evidence, but it does not prove that a customer can complete a journey or that the correct outcome was asserted.

## 6. Keep specs readable and put mechanics in shared helpers

Express the business intent in each spec: who is acting, what they do, and what must happen. Move reusable setup, fixture lookup/reset logic, selectors, navigation and interaction details into well-named shared helpers.

For example, a spec should read like: **prepare an in-stock product → add it to the cart → place the order → verify the order and total**. The helper implements the steps; the spec makes the expected behavior explicit.

Keep the business rules, important inputs and expected outcomes visible. Avoid generic helpers that hide the entire scenario or silently choose what success means.

## 7. Have zero tolerance for JavaScript errors

Do not mock, suppress or ignore JavaScript errors to make a test pass, including errors from third-party code. Configure shared runner support to fail tests on uncaught browser exceptions and unhandled promise rejections, and keep browser error logging visible.

Do not add blanket exception handlers, silence `console.error`, or introduce vendor-error allowlists. An ignored error can also hide a relevant regression and leave a broken storefront behind a green test result.

Report third-party errors upstream with a reproducible case and get the defect fixed. Update the dependency or apply a verified fix; keep the error detection active. No compromises on errors.

## 8. Deliver application data changes through data patches

Deliver application data and configuration changes through version-controlled Magento data patches. Avoid relying on manual Admin changes, ad hoc SQL or a developer's local database as the delivery mechanism.

Run the same installation and upgrade process in tests, on teammates' environments and during production releases so every environment receives the changes. A fresh test database must be able to reach the required application state from the committed code.

Declare prerequisite patches explicitly in `getDependencies()`. For example, a patch that assigns a new product attribute to an attribute set should depend on the patch that creates that attribute. Keep the ordering in the patches themselves so installation does not rely on filenames, incidental execution order or a teammate remembering a manual step.

Keep persistent application changes in data patches and disposable scenario data in the fixture lifecycle described above.
