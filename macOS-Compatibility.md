[← Roadmap](Roadmap)

**Status: Apple Silicon support is complete. Intel macOS support is not planned.**

MageLens supports Apple Silicon (`darwin/arm64` hosts running native `linux/arm64` containers) with Docker Desktop or Colima using `vz` virtualization.

## Completed validation

All eight platform, theme and browser runner combinations were qualified end-to-end: Magento Open Source and Mage-OS × Luma and Hyvä CSP × Cypress and Playwright. Coverage equivalence was verified across the complete matrix.

## Container images

On Apple Silicon, MageLens selects compatible native `linux/arm64` prebuilt PHP and runner images when the release manifest and image inputs match. The [v1.9.4 image manifest](https://github.com/MageLens/MageLens/releases/download/v1.9.4/images.json) includes ARM64 images for PHP, Cypress and Playwright. Unsupported platforms, modified inputs or an intentionally expired release manifest can use a local source build; a missing selected image requires confirmation that the release has expired. Registry, authorization and provenance failures remain errors. See [historical image retention](Historical-Image-Retention) for the release lookup and fallback rules.

The v1.9.4 Cypress runner uses Cypress 16.3.0. MageLens uses a pinned PHP build recipe and separate Cypress and Playwright runner images. See the [v1.9.4 dependency pins](https://github.com/MageLens/MageLens/blob/v1.9.4/dependencies.yaml), [PHP build](https://github.com/MageLens/MageLens/blob/v1.9.4/bin/build-php-image), and [runner images](https://github.com/MageLens/MageLens/blob/v1.9.4/docker/runner/Dockerfile).

The existing policy rejects symlinked coverage sources; source-hash and path-integrity checks remain in place. See [coverage scope](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/docs/coverage.md#coverage-scope).

## Intel macOS

**Not planned.** Intel macOS (`x86_64`) was investigated, but performance was insufficient to justify support. Intel Macs are not supported.
