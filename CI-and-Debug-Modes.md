<!-- Copyright (c)  MageLens -->

[← Roadmap](Roadmap)

**🟢 Fast and Debug modes are available in [v1.12.1](https://github.com/MageLens/MageLens/releases/tag/v1.12.1).** Choose a mode when installing a Compose store. Both modes support Cypress and Playwright. [Warden and DDEV](Container-Environment-Support) use the existing store in Magento developer mode and have no MageLens installation mode.

## Choose a mode

Run these commands from the installation directory (`compose/` in a Git checkout). Add your usual platform, theme, runner and PHP flags.

| Setting | Fast (default) | Debug |
| --- | --- | --- |
| Install | `./install.sh` | `./install.sh --debug` |
| Magento mode | `production` with compiled code and deployed static files | `developer` |
| After a code change | Run `./bin/deploy-production` before collecting coverage | Rerun coverage during development |
| Cypress Runner UI | Hidden during warm-up and tests | Visible |
| PHP coverage records | Compressed (`.pcov.gz`), read one at a time during reporting | Raw |

Use `./bin/run-coverage` in either mode. The [live browser viewer](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#watch-a-test-run) works with both runners. The choice of Fast or Debug is independent of whether tests use mock services or real integrations.

## Switch modes or resolve a mismatch

- **Stay in Debug** by repeating `--debug` every time you reinstall. Older profiles without a mode count as Debug until reinstallation.
- **Switch to Fast** with `./bin/deploy-production` or reinstall without `--debug`. To switch back, reinstall with `--debug` and your usual flags.
- **Check a run** in `coverage/run.json`. The fields `mode.magelens` and `mode.magento` record the selected and actual modes. If the Magento mode disagrees with the saved profile, coverage stops before preparation. Use the command above for the mode you want.

To compare storage formats in the same mode, run `MAGELENS_RECORDS=raw ./bin/run-coverage` or `MAGELENS_RECORDS=compressed ./bin/run-coverage`. This changes PHP record storage for one run and leaves the installed mode intact. See [run measurements](Telemetry-and-Performance) for timing and size data.

## Debug mode for LLM-to-TDD

1. Install with `--debug`. Write a Cypress or Playwright scenario for one acceptance criterion.
2. Run `./bin/run-coverage` and confirm the assertion fails for the expected reason. Check the [failed attempt](Coverage-Diagnostics-for-Failed-Runs) before editing the application.
3. Make the smallest change that satisfies the assertion. Rerun coverage and inspect **By test** to check which code the scenario reached.
4. Refactor and rerun the affected tests. Add assertions for any missing behavior. See the [worked TDD process](Best-Practices#11-use-test-driven-development-and-check-coverage-before-finishing).

## CI coverage of both modes

The [v1.12.1 qualification](https://github.com/MageLens/MageLens/actions/runs/51348825615) ran the [eight Fast combinations](Roadmap#what-exists-today) and one separate [Debug job](https://github.com/MageLens/MageLens/actions/runs/51348825615/job/158639500139) on Linux with Mage-OS, Luma, Playwright and PHP 8.4. The same-theme comparisons cover the Fast matrix.

The [original proposal](https://github.com/MageLens/MageLens/wiki/CI-and-Debug-Modes/_history) explored a different CI split, asynchronous probes, interactive pauses and debugger integration. These remain outside the scope of v1.12.1.

[Installation options](https://github.com/MageLens/MageLens/blob/v1.12.1/README.md#docker-compose) · [Run lifecycle](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#run-lifecycle) · [PHP record compression](https://github.com/MageLens/MageLens/issues/138)
