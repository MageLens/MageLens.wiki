![MageLens — See what your tests execute.](https://raw.githubusercontent.com/wiki/MageLens/MageLens/images/magelens-header.png)

MageLens shows which PHP lines, JavaScript statements, HTML/PHTML expressions and [XML declarations](XML-Configuration-Coverage) your Magento Open Source or Mage-OS tests exercise. [v1.11.1 is the latest stable release](https://github.com/MageLens/MageLens/releases/tag/v1.11.1).

**[Explore the live Cypress and Playwright reports](https://magelens.github.io/MageLens/)** to compare the same 11 journeys on Luma. Open **By directory** to see a module across languages, **By test** to inspect one attempt, or **By language** to explore a single collector.

## Try the demo in one command

With [Docker Compose and the prerequisites](https://github.com/MageLens/MageLens/blob/v1.11.1/README.md#requirements) ready, run this in an empty directory for a disposable local store.

```bash
bash -c "$(wget -qO- https://raw.githubusercontent.com/MageLens/MageLens/main/bootstrap.sh)" -- --demo
```

From a Git checkout, run `./install.sh --demo` in `compose/` instead. MageLens installs Magefan Blog 2.12.4 and [SampleTests v2.1.0](https://github.com/MageLens/SampleTests/releases/tag/v2.1.0), runs the tests and prints the coverage report URL. **Each test prepares its data on demand.** Rerun with `./bin/run-coverage` and open `coverage/index.html`.

## Choose your environment

| Setup | How to start |
| --- | --- |
| [Docker Compose](https://github.com/MageLens/MageLens/blob/v1.11.1/README.md#docker-compose) | Choose Magento Open Source or Mage-OS, Luma or Hyvä CSP, and Cypress or Playwright. Compose includes a live browser viewer. |
| [Warden or DDEV](Container-Environment-Support) | Run Playwright coverage against your existing local store. The adapters restore services after the run. [Cypress support](https://github.com/MageLens/MageLens/issues/172) is planned. |

**PHP 8.4 and 8.5** are available for Compose on AMD64 and ARM64. New installations default to 8.5. Pass `--php 8.4` or `--php 8.5` to choose a version. Reinstalling keeps the saved selection.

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

- **[Get started](https://github.com/MageLens/MageLens#quick-start)** — requirements, installation and everyday commands.
- **[Understand coverage](https://github.com/MageLens/MageLens/blob/v1.11.1/compose/docs/coverage.md)** — measurement details, report interpretation and adding your own scenarios.
- **[Follow the roadmap](Roadmap)** — supported environments, shipped features and remaining work.
- **[Upgrade a Git checkout](https://github.com/MageLens/MageLens/blob/v1.11.1/README.md#upgrade-an-installed-git-checkout)** — move an older installation into `compose/` before updating.
- **[Browse the source](https://github.com/MageLens/MageLens)** or **[report an issue](https://github.com/MageLens/MageLens/issues)**.