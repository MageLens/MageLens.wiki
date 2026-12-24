<!-- Copyright (c)  MageLens -->

[← Roadmap](Roadmap)

**Status: Apple Silicon support is complete. Intel macOS support is not planned.**

MageLens supports Apple Silicon (`darwin/arm64` hosts running native `linux/arm64` containers) with Docker Desktop or Colima using `vz` virtualization.

## Completed validation

All eight platform, theme and browser runner combinations were qualified end-to-end: Magento Open Source and Mage-OS × Luma and Hyvä CSP × Cypress and Playwright. Coverage equivalence was verified across the complete matrix. Apple Silicon qualification is separate from the [Linux and Windows release checks](Roadmap#what-exists-today).

## Container images

On Apple Silicon, MageLens selects compatible native `linux/arm64` prebuilt PHP and runner images when the release manifest and image inputs match. The [v1.12.1 image manifest](https://github.com/MageLens/MageLens/releases/download/v1.12.1/images.json) includes ARM64 images for PHP 8.4, PHP 8.5, Cypress and Playwright. New Compose installations default to PHP 8.5. Pass `--php 8.4` for PHP 8.4 or `--php 8.5` to switch back. Unsupported architectures, modified inputs or an expired release manifest can trigger a local source build. If a selected image is missing, MageLens checks that the release has expired before falling back. Registry, authorization and provenance failures remain errors. See [historical image retention](Historical-Image-Retention) for the release lookup and fallback rules.

The v1.12.1 runners use Cypress 16.6.0 and Playwright 1.66.0. MageLens uses a pinned PHP build recipe and separate Cypress and Playwright runner images. See the [v1.12.1 dependency pins](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/dependencies.yaml), [PHP build](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/bin/build-php-image), and [Core 0.4.0 runner images](https://github.com/MageLens/Core/tree/v0.4.0/browser-runner).

MageLens rejects symlinked coverage sources and checks source hashes and paths. See [coverage scope](https://github.com/MageLens/MageLens/blob/v1.12.1/compose/docs/coverage.md#coverage-scope).

## Intel macOS

**Not planned.** Intel macOS (`x86_64`) was investigated, but performance was insufficient to justify support. Intel Macs are not supported.