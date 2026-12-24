<!-- Copyright (c)  MageLens -->

[← Roadmap](Roadmap)

**Status: completed.** Windows is officially supported through WSL2. The Mage-OS/Luma/Cypress profile runs on an actual Windows host in the required CI matrix.

## Supported configuration

Run MageLens commands inside Ubuntu 24.04 under WSL2, with Docker running Linux containers and the checkout stored in the WSL Linux filesystem. From `compose/` in a Git checkout, use `./install.sh --mageos --container-only --php 8.4` to reproduce the v1.12.1 Windows profile. PHP and browsers run in containers. A new Compose installation without an explicit version defaults to PHP 8.5.

The active Windows CI case uses `windows-latest` with a local WSL2 VM. Native PowerShell/Git Bash execution, Windows ARM and checkouts mounted from a Windows drive are outside this qualified configuration.

## Release validation

The [v1.12.1 Windows job](https://github.com/MageLens/MageLens/actions/runs/51348825615/job/158639499883) passed on Mage-OS, Luma, Cypress and PHP 8.4. The [release checks](https://github.com/MageLens/MageLens/actions/runs/51348825615) covered seven Linux cases and this Windows case in Fast mode, with 64 browser and 24 CLI scenarios in total. Debug mode and the Warden and DDEV adapters ran in separate Linux jobs.

## Earlier validation

- The [Windows host feasibility run](https://github.com/MageLens/MageLens/actions/runs/41296912030) verified Linux Docker/Compose, mounts, symlinks, container DNS, Windows filesystem access and Windows-side loopback forwarding.
- The [passing Windows E2E job for v1.7.0](https://github.com/MageLens/MageLens/actions/runs/41421565922/job/125198074355) completed the Mage-OS/Luma/Cypress installation and seven acceptance scenarios, with coverage, source-preservation, cleanup and runner-recovery checks.
- The [v1.7.0 CI gate](https://github.com/MageLens/MageLens/actions/runs/41421565922) passed all nine installations and 63 acceptance scenarios, including complete same-theme report comparisons across Linux and Windows.

See the [test guide](https://github.com/MageLens/MageLens/blob/v1.12.1/tests/README.md) and [CI workflow](https://github.com/MageLens/MageLens/blob/v1.12.1/.github/workflows/ci.yml) for the maintained matrix and evidence requirements.

## Scope of support

The Windows qualification covers Mage-OS, Luma and Cypress. See the [roadmap](Roadmap#what-exists-today) for the other host profiles.

The tested `--container-only` path avoids host DNS and certificate changes. Windows browser certificate trust and automatic Windows host integration are not established by container-internal browser checks.