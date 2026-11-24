[← Roadmap](Roadmap)

**Status: planned.** Extend MageLens beyond Mark Shust's Docker Magento containers, starting with Warden and DDEV, so teams can run coverage in their existing local development environments.

## Current position and gap

MageLens currently extends Mark Shust's Docker Magento services and uses its tools for application commands. Supporting other environments requires adapting service discovery, command execution, networking, PHP instrumentation and source paths. See the [current environment setup](https://github.com/MageLens/MageLens/blob/1540eb215b166985b459b0aac18da5ba69755c96/README.md) and [Compose configuration](https://github.com/MageLens/MageLens/blob/1540eb215b166985b459b0aac18da5ba69755c96/compose.yaml).

## Proposed scope

Add Warden and DDEV integrations while retaining support for Mark Shust's containers. Let developers attach MageLens to an existing local Magento Open Source or Mage-OS project without migrating its database or replacing its development stack. Use a shared integration contract so additional container environments can be supported later.

| Area | Required behavior |
| --- | --- |
| Environment selection | Identify the environment and project explicitly; check prerequisites and report unsupported configurations before changing anything |
| Commands and services | Map application and runner commands to the selected environment, respecting its service lifecycle and project boundaries |
| Networking and viewer | Resolve the storefront URL and HTTPS configuration from browser containers; provide access to the read-only runner viewer |
| Coverage and paths | Enable PHP, JavaScript, template and XML collection; map container paths back to original project files without changing source bytes or PHP line numbers |
| Project preservation | Preserve existing configuration, dependencies, credentials and data; isolate fixtures and restore temporary instrumentation after failures or cancellation |

## Acceptance criteria

- Warden and DDEV each have a documented setup and daily coverage workflow with explicit supported versions and prerequisites.
- Isolated E2E tests validate each supported platform, theme and runner combination for every declared environment, including Cypress and Playwright.
- Shared scenarios produce comparable coverage evidence across environments, retaining fresh run IDs, zero-hit baselines, warm-up separation and source-integrity checks.
- Failed, interrupted, skipped or incomplete runs cannot publish successful reports; cleanup and browser recovery work without removing existing project data or unrelated resources.
- The existing Mark Shust workflow continues to pass the complete required E2E matrix.

## Decisions and dependencies

Choose the first supported Warden and DDEV versions and define how MageLens adds collectors and browser runners to each environment. Keep collection and report semantics shared across integrations, and coordinate source mapping with [IDE integration](IDE-Integration). Additional environments can follow once the integration contract is validated.
