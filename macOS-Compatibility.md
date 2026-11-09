[← Roadmap](Roadmap)

**Status: Apple Silicon supported and qualified; Intel Mac support is not planned.** MageLens officially supports Apple Silicon (`darwin/arm64` hosts running `linux/arm64` containers) via Docker Desktop or Colima with virtualization (`vz`). All eight platform, theme, and browser runner combinations have been qualified end-to-end with full coverage equivalence.

## Current position

Apple Silicon Macs (`darwin/arm64`) are qualified across the complete eight-combination matrix (Magento Open Source & Mage-OS × Luma & Hyvä CSP × Cypress & Playwright). On Apple Silicon, prebuilt Linux amd64 images from GHCR are not used; container images are built automatically from source with native arm64 support, including Cypress 16.2.1 source builds (`DISABLE_SNAPSHOT_REQUIRE=1`). Intel Mac support was investigated, but the performance was not efficient enough to justify supporting it. Intel Macs are not supported, and support is not planned.

The project builds a PHP image from a pinned upstream recipe and has separate Cypress and Playwright runner images. Architecture coverage must include those images and the inherited database, cache, search and web services. The pins alone do not establish that every component runs natively on both architectures. See [dependency pins](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/dependencies.yaml), [PHP build](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/bin/build-php-image), and [runner images](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/docker/runner/Dockerfile).

## Proposed validation targets

Validate supported Apple Silicon Macs using macOS versions supported by the chosen Docker Desktop release. Intel Macs are outside the support scope. Record the actual host architecture, container architecture and any emulation used rather than presenting an emulated result as native support. [Docker Desktop for Mac](https://docs.docker.com/desktop/setup/install/mac-install/).

Choose and document the required Bash and host utilities after testing the scripts with the intended default setup. Installation should not unexpectedly depend on undocumented GNU replacements or host PHP/Node tools.

## Work to complete

| Area | Investigation and deliverable |
| --- | --- |
| Images and browsers | Inspect architecture availability for every pinned image and browser binary; build and run both runner variants on each target |
| Filesystem | Check bind-mount permissions, source updates, case-sensitive path assumptions, spaces in paths and temporary-directory handling |
| Host tools | Exercise the Bash entry points, copy/archive operations and dependency parsing with the documented host utilities |
| Networking and trust | Verify custom domains, local HTTPS trust, configured ports and viewer access from a macOS browser |
| Daily workflow | Validate source edits, repeated installation, stop/start, Docker Desktop restart and cancellation recovery |
| Resources | Record Docker CPU/RAM allocation and cold versus repeated-run timings; distinguish emulation cost from application failures |

Retain the current policy rejecting symlinked coverage sources. Compatibility fixes should not bypass source-hash or path-integrity checks to make a test pass. See [coverage scope](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/docs/coverage.md#coverage-scope).

## E2E approach

Provision a Mac test host for each architecture included in the support claim. First exercise one isolated installation to locate host-specific problems. Then run all eight platform/theme/runner combinations on each declared architecture, retaining the existing checks for coverage equivalence, source preservation, cleanup and browser recovery.

The isolated harness uses `--container-only`, so separately exercise the ordinary installation path and host-browser HTTPS access. Record exact macOS/Docker versions, shell version, filesystem, resource allocation and native/emulated image choices with the evidence. Missing evidence for a supported target must remain visible as unverified.

## Acceptance criteria

- The documented setup works from a clean machine on every declared macOS architecture.
- Both Cypress and Playwright work through the shared commands and read-only viewer.
- All eight platform/theme/runner combinations pass on each declared target, with artifacts tied to the tested commit.
- Host domain and certificate setup succeeds, and generated reports open correctly in the host browser.
- Source edits are reflected in the next run; original source bytes, permissions and cleanup behavior remain correct.
- Unsupported architectures or required emulation are stated explicitly, together with observed limitations.

## Decisions and dependencies

Confirm the supported macOS version range and whether any emulation is acceptable. Coordinate directory/path normalization with [the combined report](Unified-Reports) and [IDE integration](IDE-Integration). Feed repeatable timing measurements into [performance auditing](Telemetry-and-Performance).
