<!-- Copyright (c)  MageLens -->

[← Roadmap](Roadmap)

**🟢 [v1.12.1](https://github.com/MageLens/MageLens/releases/tag/v1.12.1) supports Cypress and Playwright on existing stores.** Copy a running Mark Shust store into an independent MageLens project, or run coverage directly against a local Warden or DDEV store. For a fresh store or the [Blog demo](Home#try-the-demo-in-one-command), use [Docker Compose](https://github.com/MageLens/MageLens/blob/v1.12.1/README.md#docker-compose).

## Copy a running Mark Shust store

Leave the source store running. From a fresh MageLens workspace, preview the copy first. Pass the Docker Magento root containing `compose.yaml`, one level above `src/`.

```bash
./install.sh --from-markshust ../my-shop --dry-run
```

Check the detected platform, PHP version, destination, domain and ports. Review the [requirements and recovery steps](https://github.com/MageLens/MageLens/blob/v1.12.1/README.md#copy-a-running-mark-shust-project) before removing `--dry-run`. Add `--playwright` or `--debug` as needed.

MageLens copies the application, local media and database into a separate Docker project. It keeps the configured theme and original `env.php`, using a separate runtime configuration for local services. Keep both files private and review external integrations before testing. The stores do not sync.

To resume an interrupted copy, rerun the same installation command in the same workspace. After a successful copy, omit `--from-markshust` on maintenance installs and repeat your runner, mode and `--container-only` flags as applicable. Run `./bin/run-coverage` in the copy after adding your tests.

## Before you start

For Warden and DDEV, prepare the existing local Magento Open Source or Mage-OS store.

1. Extract the [release source archive](https://github.com/MageLens/MageLens/releases/tag/v1.12.1) **outside** the store. Run the adapter commands from the extracted `compose/` directory.
2. Start a bind-mounted development store with working HTTPS. Use Magento developer mode. Disable `full_page` and `block_html` caches, static file signing, asset merging, minification and bundling.
3. Choose one runner. **Playwright is the default** for both adapters. Put specs in MageLens’s `playwright/e2e/` or a store module’s `Test/Playwright/` and import the [MageLens Playwright fixture](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#use-your-project). For **Cypress**, use `cypress/e2e/` or `Test/Cypress/` and add `--cypress`.

## Warden

Set `WARDEN_VARNISH=0` and stop Varnish for this store. Have `flock` available and run as the same numeric user as Warden PHP. Pass the directory containing the Warden `.env`.

```bash
./bin/warden-coverage /absolute/path/to/warden-store             # Playwright
./bin/warden-coverage /absolute/path/to/warden-store --cypress   # Cypress
```

## DDEV

Use a bind mount with Mutagen disabled and no existing sync session or volume. Start the project with `ddev start`. Have `flock` or Perl available and run as the same user as DDEV. Pass the Magento root containing `.ddev/config.yaml`.

```bash
./bin/ddev-coverage /absolute/path/to/ddev-store             # Playwright
./bin/ddev-coverage /absolute/path/to/ddev-store --cypress   # Cypress
```

## Results and recovery

The first run prepares coverage tooling. Both adapters temporarily restart services and restore them when the run finishes. The adapters reject a symlinked `coverage/` directory. Open `coverage/index.html` in the MageLens project. The live viewer is available in Compose only.

If restoration is incomplete after an interruption, wait for the run to stop. Use the matching adapter with only the store path and `--restore`, even after a Cypress run.

```bash
./bin/warden-coverage /absolute/path/to/warden-store --restore
./bin/ddev-coverage /absolute/path/to/ddev-store --restore
```

## Tested scope

The [v1.12.1 release checks](https://github.com/MageLens/MageLens/actions/runs/51348825615) exercised Warden 0.16.1 and DDEV 1.25.6 with both runners in four Linux jobs on Mage-OS, PHP 8.4 and Luma. The [eight Compose combinations](Roadmap#what-exists-today) have their own qualification.

[Full adapter instructions](https://github.com/MageLens/MageLens/blob/v1.12.1/README.md#use-an-existing-store) · [Unified report](Unified-Report)
