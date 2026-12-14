[← Roadmap](Roadmap)

**🟢 Available in [v1.11.1](https://github.com/MageLens/MageLens/releases/tag/v1.11.1) with Playwright.** Run coverage against an existing local Magento Open Source or Mage-OS store in Warden or DDEV. For a fresh store, Cypress or the one-command demo, use [Docker Compose](https://github.com/MageLens/MageLens/blob/v1.11.1/README.md#docker-compose).

## Before you start

1. Download the [release source archive](https://github.com/MageLens/MageLens/releases/tag/v1.11.1) and extract it **outside** the store. Run the commands below from the extracted `compose/` directory.
2. Start a bind-mounted development store with working HTTPS. Use Magento developer mode. Disable `full_page` and `block_html` caches, static file signing, asset merging, minification and bundling.
3. Put Playwright specs in MageLens’s `playwright/e2e/` or a store module’s `Test/Playwright/`. Import the [MageLens Playwright fixture](https://github.com/MageLens/MageLens/blob/v1.11.1/compose/docs/coverage.md#use-your-project) so the browser run collects coverage.

## Warden

Set `WARDEN_VARNISH=0` and stop Varnish for this store. Have `flock` available and run as the same numeric user as Warden PHP. Pass the directory containing the Warden `.env`.

```bash
./bin/warden-coverage /absolute/path/to/warden-store
```

## DDEV

Use a bind mount with Mutagen disabled and no existing sync session or volume. Start the project with `ddev start`. Have `flock` or Perl available and run as the same user as DDEV. Pass the Magento root containing `.ddev/config.yaml`.

```bash
./bin/ddev-coverage /absolute/path/to/ddev-store
```

## Results and recovery

The first run prepares coverage tooling. Both adapters temporarily restart services and restore them when the run finishes. Open `coverage/index.html` in the MageLens project. The live viewer is available in Compose only. If an interruption leaves restoration incomplete, wait for the run to stop and repeat the same adapter command with `--restore`.

## Tested scope and remaining work

The [v1.11.1 release checks](https://github.com/MageLens/MageLens/actions/runs/49160070972) exercised Warden 0.16.1 and DDEV 1.25.6 in separate Linux jobs with Mage-OS, PHP 8.4, Luma and Playwright. The [eight Compose combinations](Roadmap#what-exists-today) have their own qualification.

🔵 [Cypress on existing stores](https://github.com/MageLens/MageLens/issues/172) remains open. Future adapters should reuse the [environment adapter](https://github.com/MageLens/Core/tree/v0.3.0/environmentAdapter), preserve the store and original source paths, keep warm-up separate and verify service restoration after failures.

[Full setup instructions](https://github.com/MageLens/MageLens/blob/v1.11.1/README.md#use-an-existing-store) · [Unified report](Unified-Report)