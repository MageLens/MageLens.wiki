<!-- Copyright (c)  MageLens -->

![MageLens — See what your tests execute.](https://raw.githubusercontent.com/wiki/MageLens/MageLens/images/magelens-header.png)

MageLens shows which PHP lines, JavaScript statements, HTML/PHTML expressions and [XML declarations](XML-Configuration-Coverage) your Magento Open Source or Mage-OS tests exercise. [v1.12.1 is the latest stable release](https://github.com/MageLens/MageLens/releases/tag/v1.12.1).

**[Explore the live Cypress and Playwright reports](https://magelens.github.io/MageLens/)** to compare 10 storefront and Admin journeys on Luma and Hyvä CSP. Open **By directory** to see a module across languages, **By test** to inspect one attempt, or **By language** to explore a single collector.

## Try the demo in one command

With [Docker Compose and the prerequisites](https://github.com/MageLens/MageLens/blob/v1.12.1/README.md#requirements) ready, run this in an empty directory for a disposable local store.

```bash
bash -c "$(wget -qO- https://raw.githubusercontent.com/MageLens/MageLens/main/bootstrap.sh)" -- --demo
```

The default demo uses **Mage-OS, Luma and Cypress** and needs no Magento Marketplace keys. Add `--hyva` for Hyvä CSP, `--playwright` for Playwright or both. From a Git checkout, run `./install.sh --demo` in `compose/` with the same options.

MageLens installs [SampleTests 3.1.0](https://github.com/MageLens/SampleTests/releases/tag/3.1.0), Mage-OS Blog 2.0.0 and, on Hyvä CSP, Blog Hyvä 1.0.0. Each test [prepares its own data](Best-Practices#15-prepare-browser-fixtures-outside-coverage) before navigation. Open the printed report URL or `coverage/index.html`. Run the suite again with `./bin/run-coverage`.

Try the [Hyvä customer menu example](Unified-Report#inspect-the-customer-menu) to see which Alpine bindings ran, or find the article with a deliberate duplicate attribute in [HTML validation](HTML5-Markup-Validity-Audit).

## Choose your environment

Run the commands below from the installation directory (`compose/` in a Git checkout).

| Setup | How to start |
| --- | --- |
| [New Docker Compose store](https://github.com/MageLens/MageLens/blob/v1.12.1/README.md#docker-compose) | Run `./install.sh` for Mage-OS or `./install.sh --magento` for Magento Open Source. Add `--debug` for development. Both runners include a live browser viewer. |
| [Running Mark Shust store](Container-Environment-Support#copy-a-running-mark-shust-store) | Preview a separate copy of the application, media and database with `./install.sh --from-markshust ../my-shop --dry-run`. |
| [Warden or DDEV](Container-Environment-Support) | Run Playwright on the existing local store or add `--cypress` to the adapter command. Both adapters restore services after the run. |

New Compose installations use **PHP 8.5** on AMD64 and ARM64. Select `--php 8.4` or `--php 8.5` to change the saved version. [Fast mode](CI-and-Debug-Modes) is the default. Run `./bin/deploy-production` after code changes in Fast mode.

## Upgrade an existing installation

The [v1.12.1 stack](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/dependencies.yaml) includes Mage-OS 4.2.0, Docker Magento 54.1.0 and Hyvä CSP 1.5.7. PHP coverage still uses PCOV. The PHP image no longer includes Blackfire.

1. **Back up your database** before adopting the [service updates](https://github.com/MageLens/MageLens/releases/tag/v1.12.1), which include MariaDB 11.8. Use a fresh project for the new demo. The previous Magefan Blog demo cannot be converted in place.
2. After updating MageLens, rerun `./install.sh` with your platform, theme, runner, PHP version and mode flags to rebuild the PHP collector and browser runner and apply Hyvä updates. **Repeat `--debug` to stay in developer mode.** Omitting it selects Fast mode.
3. Add `--magento` to scripts that create Magento Open Source stores. Existing installations retain their platform. For a project copied into `src/`, the installer detects the platform from `composer.json`.

## Explore the results

- [Browse the unified report](Unified-Report) or [find every file in a module](Unified-Reports).
- [Query coverage in SQLite](Machine-readable-reports) with `./bin/run-coverage --include-machine-report`. Add [`--measure`](Telemetry-and-Performance) to capture stage timings.
- [Inspect a failed run](Coverage-Diagnostics-for-Failed-Runs) using test outcomes, screenshots and HTML snapshots.

## Why MageLens?

MageLens grew out of a real-world Magento project with **600+ E2E tests**, where coverage helped uncover forgotten features, broken functionality, and legacy template overrides the tests never exercised.

The team observed **low coverage overhead and near-native performance** while measuring PHP, JavaScript and templates on that project.

## Watch MageLens in action

Two hands-on demonstrations by Vitalii Boiko on [The Guilty Magento Developer](https://www.youtube.com/@GuiltyMagentoDev). Select a preview to watch on YouTube.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://www.youtube.com/watch?v=bjG2btzsPaY"><img src="https://i.ytimg.com/vi/bjG2btzsPaY/hqdefault.jpg" alt="Watch MageLens: Full Magento 2 Code Coverage with Cypress" width="420"></a>
      <h3><a href="https://www.youtube.com/watch?v=bjG2btzsPaY">MageLens: Full Magento 2 Code Coverage with Cypress | PHP, JavaScript &amp; Templates</a></h3>
      <p>Set up MageLens, run Cypress tests, and inspect PHP, JavaScript and template coverage.</p>
      <p><a href="https://www.youtube.com/watch?v=bjG2btzsPaY">▶ Watch on YouTube</a> · 16 minutes</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://www.youtube.com/watch?v=oRFNWlqzkys"><img src="https://i.ytimg.com/vi/oRFNWlqzkys/hqdefault.jpg" alt="Watch What Do Your Hyvä Tests Actually Cover? MageLens and Playwright" width="420"></a>
      <h3><a href="https://www.youtube.com/watch?v=oRFNWlqzkys">What Do Your Hyvä Tests Actually Cover? | MageLens + Playwright</a></h3>
      <p>Explore PHP and PHTML coverage of the elgentos Magento 2 Playwright suite on Hyvä and identify testing gaps.</p>
      <p><a href="https://www.youtube.com/watch?v=oRFNWlqzkys">▶ Watch on YouTube</a> · 19 minutes</p>
    </td>
  </tr>
</table>

## Explore the project

- **[Get started](https://github.com/MageLens/MageLens/blob/v1.12.1/README.md#quick-start)** — requirements, installation and everyday commands.
- **[Understand coverage](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md)** — measurement details, report interpretation and adding your own scenarios.
- **[Follow the roadmap](Roadmap)** — supported environments, shipped features and remaining work.
- **[Upgrade a Git checkout](https://github.com/MageLens/MageLens/blob/v1.12.1/README.md#upgrade-an-installed-git-checkout)** — move an older installation into `compose/` before updating.
- **[Browse the source](https://github.com/MageLens/MageLens)** or **[report an issue](https://github.com/MageLens/MageLens/issues)**.