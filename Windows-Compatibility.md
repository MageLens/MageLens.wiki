[← Roadmap](Roadmap)

**Status: planned.** Establish a reliable Windows installation and coverage workflow, then protect it with automated E2E testing on a Windows host.

## Current position and gap

The [requirements](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/README.md#requirements) list Linux and macOS. MageLens uses Bash entry points, host UID/GID values, bind-mounted source and a host domain helper that edits `/etc/hosts` before invoking the upstream certificate tool. These are concrete host dependencies even though PHP and browsers run in containers. See [shared helpers](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/bin/common), [domain setup](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/bin/expose-tools), and [Compose configuration](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/compose.yaml).

The existing isolated tests install with `--container-only`, and their HTTPS/viewer checks execute inside a container. They do not prove Windows DNS resolution, browser certificate trust, or browser access from Windows. See the [E2E harness](https://github.com/VitaliyBoyko/MageLens/blob/86599434e9596235d3432c39225a6ea1219ebed6/tests/e2e-isolated.sh).

## Proposed support target

Start with a supported Windows release, WSL 2, a named Linux distribution, and Docker Desktop using Linux containers. Run MageLens commands inside WSL and keep the checkout in its Linux filesystem. Docker recommends that filesystem for bind-mounted source performance and file-change delivery. Record exact versions when validating this target. [Docker WSL guidance](https://docs.docker.com/desktop/features/wsl/best-practices/).

Native PowerShell/Git Bash execution and Windows ARM should remain separate support decisions until tested. Do not treat a working WSL installation as evidence for every Windows configuration.

## Work to complete

| Area | Investigation and deliverable |
| --- | --- |
| Environment detection | Check Docker availability, Linux-container mode, Compose requirements and the selected WSL environment; give an actionable failure before installation starts |
| Source files | Test executable bits, LF/CRLF checkout behavior, spaces in paths, permissions and source hashes; document the supported checkout location |
| Host access | Verify storefront, Admin and read-only viewer from a Windows browser; handle Windows and WSL DNS/certificate stores explicitly |
| Lifecycle | Check installation, reruns, source edits, service restart, cancellation, cleanup and recovery without removing unrelated Docker resources |
| Reports | Open the generated report from Windows and verify that source paths and links resolve correctly |

## E2E approach

Use a Windows machine or runner with a working WSL 2/Docker environment. Prove that environment first; a Windows runner label alone is insufficient. Start with the existing Mage-OS/Luma smoke path to investigate failures without Marketplace credentials, then execute the full twelve-combination matrix for the declared Windows target. Keep Magento credentials confined to the existing isolated credential mechanism.

Add host-side checks for Windows browser access and the ordinary installer path alongside the container-only matrix. Capture Windows, WSL, distribution, Docker, architecture and filesystem details with the test artifacts. Keep the same coverage, unchanged-source, no-skipped-tests and runner-recovery assertions as the existing suite.

## Acceptance criteria

- A fresh Windows machine can follow the documented supported path through installation, tests, report browsing and service restart.
- All twelve combinations pass on the declared target, with reports and logs linked to the tested commit and host configuration.
- Windows browser access to the storefront, Admin and viewer is demonstrated; container-internal access alone does not satisfy this criterion.
- Editing source from the intended editor workflow updates the next coverage run without corrupting original files or leaving ownership problems.
- Failed and interrupted runs retain useful diagnostics and clean only their own test resources.

## Decisions and dependencies

Select the initial Windows version, WSL distribution and maintained runner before claiming support. Decide whether Windows-mounted checkouts are supported or documented as outside the first target. Coordinate source-path handling with [IDE integration](IDE-Integration) and record timings for [performance auditing](Telemetry-and-Performance).
