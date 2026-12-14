[← Roadmap](Roadmap)

**Status: Apple Silicon support is complete. Intel macOS support is not planned.**

MageLens supports Apple Silicon (`darwin/arm64` hosts running native `linux/arm64` containers) with Docker Desktop or Colima using `vz` virtualization.

## Completed validation

All eight platform, theme and browser runner combinations were qualified end-to-end: Magento Open Source and Mage-OS × Luma and Hyvä CSP × Cypress and Playwright. Coverage equivalence was verified across the complete matrix. Apple Silicon qualification is separate from the [Linux and Windows release checks](Roadmap#what-exists-today).

## Container images

On Apple Silicon, MageLens selects compatible native `linux/arm64` prebuilt PHP and runner images when the release manifest and image inputs match. The [v1.11.1 image manifest](https://github.com/MageLens/MageLens/releases/download/v1.11.1/images.json) includes ARM64 images for PHP 8.4, PHP 8.5, Cypress and Playwright. New Compose installations default to PHP 8.5. Pass `--php 8.4` for PHP 8.4 or `--php 8.5` to switch back. Unsupported platforms, modified inputs or an intentionally expired release manifest can use a local source build; a missing selected image requires confirmation that the release has expired. Registry, authorization and provenance failures remain errors. See [historical image retention](Historical-Image-Retention) for the release lookup and fallback rules.

The v1.11.1 runners use Cypress 16.5.1 and Playwright 1.65.2. MageLens uses a pinned PHP build recipe and separate Cypress and Playwright runner images. See the [v1.11.1 dependency pins](https://github.com/MageLens/MageLens/blob/v1.11.1/compose/dependencies.yaml), [PHP build](https://github.com/MageLens/MageLens/blob/v1.11.1/compose/bin/build-php-image), and [runner images](https://github.com/MageLens/MageLens/blob/v1.11.1/compose/docker/runner/Dockerfile).

The existing policy rejects symlinked coverage sources; source-hash and path-integrity checks remain in place. See [coverage scope](https://github.com/MageLens/MageLens/blob/v1.11.1/compose/docs/coverage.md#coverage-scope).

## Intel macOS

**Not planned.** Intel macOS (`x86_64`) was investigated, but performance was insufficient to justify support. Intel Macs are not supported.