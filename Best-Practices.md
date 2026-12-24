<!-- Copyright (c)  MageLens -->

These practices keep MageLens scenarios reliable, fast and useful as executable documentation. They apply to Cypress and Playwright; the selector guidance also applies to application JavaScript in general.

## 1. Use stable IDs and attributes for behavior

Prefer stable, meaningful IDs and dedicated attributes such as `data-action` or `data-testid` when locating elements. Avoid CSS classes as JavaScript hooks or test selectors: a styling change should not break application behavior or a customer journey test.

For example, select `#checkout-submit` or `[data-action="place-order"]` instead of `.btn.primary.large`. Keep these identifiers stable across visual redesigns and put repeated selectors in shared helpers.

## 2. Install from scratch and keep the test database small

Build the test environment from a fresh installation. Avoid both full database dumps and trimmed production dumps as the foundation of the suite.

Keep seed definitions in version-controlled files and create only the records each scenario needs through fixtures and setup helpers. Make the initial state explicit and reproducible, including the configuration and relationships the scenario relies on. A small database makes setup, lookups and debugging easier and avoids hidden dependencies on historical store data.

## 3. Reuse fixtures by hashing their defining attributes

Looking up an existing fixture is usually cheaper than creating it again. Products are a common example, but the same pattern applies to customers, categories, rules and other test objects.

Give each fixture a meaningful name in the spec, such as `inStockSimpleProduct`. In the fixture helper, resolve defaults and hash the full expected fixture definition, including nested values such as website assignments, stock and product options. Serialize object keys in a consistent order and preserve list order wherever it affects behavior. Compute the hash before adding generated identifiers so the same definition produces the same key on every run.

Use that hash in the stored object’s lookup identifier. For example, the spec requests `inStockSimpleProduct`, and the helper creates or finds the product by SKU `ml-<fixture-hash>`. For an object without a SKU, use a hash-derived unique code or name that the application can search. A changed fixture definition gets a new key. If a test changes the stored object, the helper can still use the original key to find it and restore the declared baseline. For mutable fixtures shared across parallel runs, include the worker’s namespace in the stored identifier, for example `ml-<worker>-<fixture-hash>`.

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

Cover **every agreed customer journey and acceptance criterion**, including important failure paths. Do not chase 100% code coverage as an end in itself.

Use coverage to discover behavior that the suite may have missed. A high percentage is useful evidence, but it does not prove that a customer can complete a journey or that the correct outcome was asserted.

## 6. Keep specs readable and put mechanics in shared helpers

Express the business intent in each spec: who is acting, what they do, and what must happen. Move reusable setup, fixture lookup/reset logic, selectors, navigation and interaction details into well-named shared helpers.

For example, a spec should read like: **prepare an in-stock product → add it to the cart → place the order → verify the order and total**. The helper implements the steps; the spec makes the expected behavior explicit.

Keep the business rules, important inputs and expected outcomes visible. Avoid generic helpers that hide the entire scenario or silently choose what success means.

## 7. Have zero tolerance for JavaScript errors

Do not mock, suppress or ignore JavaScript errors to make a test pass, including errors from third-party code. Configure shared runner support to fail tests on uncaught browser exceptions and unhandled promise rejections, and keep browser error logging visible.

Do not add blanket exception handlers, silence `console.error`, or introduce vendor-error allowlists. An ignored error can also hide a relevant regression and leave a broken storefront behind a green test result.

Report third-party errors upstream with a reproducible case and get the defect fixed. Update the dependency or apply a verified fix; keep the error detection active.

## 8. Deliver application data changes through data patches

Deliver application data and configuration changes through version-controlled Magento data patches. Avoid relying on manual Admin changes, ad hoc SQL or a developer's local database as the delivery mechanism.

Run the same installation and upgrade process in tests, on teammates' environments and during production releases so every environment receives the changes. A fresh test database must be able to reach the required application state from the committed code.

Declare prerequisite patches explicitly in `getDependencies()`. For example, a patch that assigns a new product attribute to an attribute set should depend on the patch that creates that attribute. Keep the ordering in the patches themselves so installation does not rely on filenames, incidental execution order or a teammate remembering a manual step.

Keep persistent application changes in data patches and disposable scenario data in the fixture lifecycle described above.

## 9. Wait for an observable outcome

After placing an order, assert that the shopper sees the order confirmation. A fixed delay can expire before checkout finishes on a slow run and wastes time on a fast one.

For a storefront that displays “Thank you for your purchase!”, both runners can retry the assertion until the confirmation appears.

```js
// Cypress
cy.contains('Thank you for your purchase!').should('be.visible')
```

```js
// Playwright
await expect(page.getByText('Thank you for your purchase!', { exact: true })).toBeVisible()
```

If a Cypress test also needs to inspect the order response, register an intercept before submitting the order and wait on its alias. Keep the confirmation assertion so the test checks what the shopper sees.

## 10. Scope acceptance tests to the merchant’s installation

When extending Magento or Mage-OS, start with the journeys the merchant depends on. Typical examples include placing an order with an enabled payment method, handling the last unit in stock, and letting a signed-in customer find the order in their account. Choose scenarios and failure paths from the merchant’s acceptance criteria.

Prioritize custom modules in `app/code` and the installed extensions that change those journeys, including modules installed through Composer under `vendor/`. Exercise core behavior wherever the journey depends on it. A merchant acceptance suite does not need a test for every feature shipped in `vendor/`.

A core change needs scenarios for each supported configuration that changes the expected behavior. A merchant project can use one version-controlled snapshot of its deployed configuration as the baseline and update it when the merchant changes a setting. For example, core inventory tests may need to exercise backorders both enabled and disabled. For a store that always disables backorders, test that a shopper can order the last unit and that the next shopper sees it as unavailable. Add another configuration case when the merchant actually uses it, for example on a second website.

## 11. Use test-driven development and check coverage before finishing

1. **Red.** Write a Cypress or Playwright scenario for one acceptance criterion. Run it against the current application and confirm the assertion fails because the required behavior is missing. Resolve fixture or setup errors first. If the behavior already works, keep the passing test as regression coverage.
2. **Implement.** Make the smallest application change that satisfies the criterion. Preserve the assertion that demonstrated the failure.
3. **Green.** Rerun the scenario and confirm it passes. Run the existing tests affected by the change.
4. **Check coverage.** Inspect a fresh MageLens report for the changed module or theme. Check that the scenario exercised the intended code and look for a missed customer outcome. For example, a passing discount test can exercise the coupon success path while leaving the rejection path untouched.
5. **Green again.** Add a scenario for each meaningful gap. For the coupon example, apply it to an ineligible cart, assert that the shopper sees the rejection, and verify that the total stays the same. Fix any defect the new test exposes, then rerun the affected scenarios and collect fresh coverage.

For a Compose store, install with [`--debug`](CI-and-Debug-Modes) to work in developer mode. In Fast mode, run `./bin/deploy-production` after code changes.

For LLM-assisted TDD, keep the acceptance criteria, failing assertion, implementation and coverage review in the same conversation so the agent can use the evidence from each run. The [MageLens TDD guide](https://magelens.dev/guides/test-driven-development/) includes the prompts for each stage.

## 12. Run functional tests on every pull request and E2E tests on releases

Keep one version of each merchant journey. Run the same spec with the same shopper actions and business assertions in both modes. Configure the third-party integrations in the test environment so the spec can run in either mode.

| When | How to run the journey |
| --- | --- |
| **Every pull request — functional** | Run the real storefront and Magento application with deterministic third-party responses. For example, use WireMock to replay responses for shipping quotes and payment decisions. An unexpected provider request should fail the run so a missing mapping is visible. |
| **Each release — E2E** | Run the release journeys against the integrated application. Connect every third-party provider exercised by the journey to its authorized sandbox and use the provider’s supported test data. This exercises the actual request, response and callbacks the journey depends on. |

For example, use the same declined-payment spec in both runs. On the PR, the payment mock returns a decline. On the release, a sandbox test card triggers the decline. Both runs assert that the shopper sees the decline message and can select another payment method.

## 13. Run fixture self-tests before launching the suite

Check fixtures when they become available. Verify shared prerequisites before the first scenario. For data created on demand, run the same check in the setup helper before the scenario uses it. Look up each fixture by its expected hash-derived identifier, then compare the stored fields and relationships with the declared baseline. The SKU can still match even if a previous test changed the product’s price or website assignment.

- **Immutable fixture.** If a stored value differs, fail preflight and block the suite until the discrepancy is fixed. Report the fixture name, lookup key, changed field, and expected and actual values. Keep the record available for diagnosis. For example, if `inStockSimpleProduct` has a baseline price of 20 and the stored price is 15, report both values and stop before checkout runs.
- **Mutable fixture.** Use the fixture helper to restore the worker’s copy to its baseline and verify the result. If the reset is incomplete, block the suite. Keep the per-scenario reset in place so each scenario starts with its own expected state.

Test the preflight check itself with a disposable fixture. Change an immutable field and verify that the suite cannot start. Restore the field and verify that the check passes. For a mutable fixture, make the same change and verify that the reset restores the baseline.

## 14. Keep databases and E2E credentials out of Git

Keep database files and SQL dumps out of the repository, including dumps from test and sandbox environments. Commit the data patches and synthetic fixture definitions that rebuild the test database from a fresh installation.

Store database passwords, test-account passwords and provider API keys in the CI secret store. Sandbox credentials follow the same rule. For release E2E runs, inject each credential as an environment variable only into the step or service that needs it. For example, a GitHub Actions step can map `PAYMENT_API_KEY` to `${{ secrets.PAYMENT_SANDBOX_API_KEY }}` in its `env` block. On another CI runner, use its secret store to populate the equivalent environment variable. Keep secret values out of workflow files, test logs and report artifacts.

PR functional runs use WireMock and can run without provider sandbox credentials. [Using secrets in GitHub Actions](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)

## 15. Prepare browser fixtures outside coverage

Keep Cypress and Playwright specs, support files, and fixture setup in JavaScript or TypeScript where supported. Share the fixture definitions and find-or-create helpers across runners. Use Magento or extension Web APIs where they support the operation. For gaps, use an existing JavaScript database helper or `n98-magerun2` against the local test database.

**Prepare data on demand.** Each test creates or finds the records it needs and verifies them before the browser navigates. Keep those requests and commands separate from measured traffic. Setup can execute application code and inflate the coverage attributed to a journey.

In the [Blog demo](Home#try-the-demo-in-one-command), SampleTests prepares each journey in the PHP container without browser coverage cookies or CLI collection flags. Run `./install.sh --demo` from `compose/` for the first run and `./bin/run-coverage` for reruns. Both commands handle fixture preparation automatically. [Browser fixture guide](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#prepare-browser-fixtures)

Avoid invoking custom PHP scripts from browser tests. `Test/MageLens/hooks.php` is an optional compatibility mechanism for existing suites and is deprecated for new browser test setup.

## Glossary

| Term | Question it answers | Checkout example |
| --- | --- | --- |
| **Functional test** | Does the feature behave as specified for these inputs? | When the payment provider declines a payment, checkout shows the shopper a decline message. A functional run can supply that response through a mock. |
| **End-to-end (E2E) test** | Does the whole journey work across the systems it uses? | The shopper submits the order, Magento calls the payment provider’s sandbox, and the shopper sees the outcome returned through that integration. |
| **Acceptance test** | Does the result satisfy an agreed business requirement? | If a payment is declined, the shopper sees a message and can choose another payment method. The assertions check both parts of that criterion. |

The same checkout scenario can verify an acceptance criterion on a pull request and again during a release. “Acceptance” describes why the scenario exists. [Practice 12](#12-run-functional-tests-on-every-pull-request-and-e2e-tests-on-releases) explains how the provider setup changes between runs.