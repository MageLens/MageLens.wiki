[← Roadmap](Roadmap)

**Status: completed.** Windows is officially supported through WSL2. The Mage-OS/Luma/Cypress profile runs on an actual Windows host in the required CI matrix.

## Supported configuration

Run MageLens commands inside Ubuntu 24.04 under WSL2, with Docker running Linux containers and the checkout stored in the WSL Linux filesystem. The tested installation uses `./install.sh --mageos --container-only`; PHP and browsers run in containers.

The active Windows CI case uses `windows-latest` with a local WSL2 VM. Native PowerShell/Git Bash execution, Windows ARM and checkouts mounted from a Windows drive are outside this qualified configuration.

## Completed validation

- The [Windows host feasibility run](https://github.com/MageLens/MageLens/actions/runs/41296912030) verified Linux Docker/Compose, mounts, symlinks, container DNS, Windows filesystem access and Windows-side loopback forwarding.
- The [passing Windows E2E job for v1.7.0](https://github.com/MageLens/MageLens/actions/runs/41421565922/job/125198074355) completed the Mage-OS/Luma/Cypress installation and seven acceptance scenarios, with coverage, source-preservation, cleanup and runner-recovery checks.
- The [required CI gate](https://github.com/MageLens/MageLens/actions/runs/41421565922) passed all nine installations and 63 acceptance scenarios, including complete same-theme report comparisons across Linux and Windows.

See the [test guide](https://github.com/MageLens/MageLens/blob/v1.7.0/tests/README.md) and [CI workflow](https://github.com/MageLens/MageLens/blob/v1.7.0/.github/workflows/ci.yml) for the maintained matrix and evidence requirements.

## Scope of support

The Windows qualification covers Mage-OS, Luma and Cypress. The full eight platform/theme/runner combinations are qualified on Linux.

The tested `--container-only` path avoids host DNS and certificate changes. Windows browser certificate trust and automatic Windows host integration are not established by container-internal browser checks.
