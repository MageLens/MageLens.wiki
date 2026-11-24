![MageLens — See what your tests execute.](https://raw.githubusercontent.com/wiki/MageLens/MageLens/images/magelens-header.png)

MageLens is a Docker-based development and testing environment for **Magento Open Source and Mage-OS**. Run end-to-end tests with **Cypress or Playwright** to see which PHP lines, JavaScript statements and HTML/PHTML template expressions they execute. The **[XML coverage report](XML-Configuration-Coverage)** in MageLens 1.10.0 shows which Magento configuration and layout declarations affected those journeys.

Work with **Luma or Hyvä**, watch tests through the live browser viewer, and inspect coverage to find the application behavior your tests have missed. PHP, Composer, Node and the browser tooling run in containers.

> **[Open the live Playwright coverage report](https://magelens-coverage-demo.vitaliyboykostarkon.chatgpt.site/)** to explore XML, PHP, JavaScript and template results from the same run.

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
- **[Understand coverage](https://github.com/MageLens/MageLens/blob/HEAD/docs/coverage.md)** — measurement details, report interpretation and adding your own scenarios.
- **[Follow the roadmap](Roadmap)** — platform compatibility, a combined directory report, IDE integration, telemetry and planned integrations.
- **[Browse the source](https://github.com/MageLens/MageLens)** or **[report an issue](https://github.com/MageLens/MageLens/issues)**.
