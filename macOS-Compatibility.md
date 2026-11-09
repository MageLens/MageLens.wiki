[← Roadmap](Roadmap)

**Status: Apple Silicon support is complete. Intel macOS support is not planned.**

MageLens supports Apple Silicon (`darwin/arm64` hosts running native `linux/arm64` containers) with Docker Desktop or Colima using `vz` virtualization.

## Completed validation

All eight platform, theme and browser runner combinations were qualified end-to-end: Magento Open Source and Mage-OS × Luma and Hyvä CSP × Cypress and Playwright. Coverage equivalence was verified across the complete matrix.

## Container images

On Apple Silicon, prebuilt Linux amd64 images from GHCR are not used. Container images are built automatically from source with native ARM64 support, including Cypress 16.2.1 source builds (`DISABLE_SNAPSHOT_REQUIRE=1`). MageLens builds a PHP image from a pinned upstream recipe and uses separate Cypress and Playwright runner images. See [dependency pins](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/dependencies.yaml), [PHP build](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/bin/build-php-image), and [runner images](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/docker/runner/Dockerfile).

The existing policy rejects symlinked coverage sources; source-hash and path-integrity checks remain in place. See [coverage scope](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/docs/coverage.md#coverage-scope).

## Intel macOS

**Not planned.** Intel macOS (`x86_64`) was investigated, but performance was insufficient to justify support. Intel Macs are not supported.
