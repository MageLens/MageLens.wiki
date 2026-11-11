[← Roadmap](Roadmap)

**Status: planned.** Extend prebuilt image availability beyond the latest MageLens release while keeping registry growth, GitHub policies and cleanup manageable. The retention window and storage budget are design decisions, not current guarantees. No cleanup behavior is changed by this proposal.

## Current behavior

The [release workflow](https://github.com/MageLens/MageLens/blob/main/.github/workflows/release.yml) qualifies and publishes PHP, Cypress and Playwright images for amd64 and arm64, with digests recorded in an `images.json` release asset. The [image resolver](https://github.com/MageLens/MageLens/blob/main/bin/image-inputs.cjs) looks up the latest release manifest and checks the checkout version, image input fingerprints, supported platforms and digests. The [image preparation workflow](https://github.com/MageLens/MageLens/blob/main/bin/prepare-images) validates image provenance and supports a local-build fallback for unsupported inputs or architectures.

The current [pruner](https://github.com/MageLens/MageLens/blob/main/tests/release/prune-images.cjs) builds its keep set from the latest published release's manifest and removes package versions outside that set. As a result, older release images are not guaranteed to remain available. Keeping historical digests alone is insufficient: the resolver must also select the matching release manifest. Existing old release code that only queries the latest manifest will not automatically gain historical lookup.

## Goals

- Make prebuilt images available for a documented set of previous releases, without implying indefinite retention.
- Ensure an eligible checkout selects its own qualified manifest and compatible image inputs for the requested architecture.
- Bound registry growth using measured usage and a clear retention policy while preserving current release availability.
- Keep Magento installation usable when a historical image is outside the supported window, using an explicitly documented local-build path where supported.

## GitHub registry constraints

GitHub currently documents that [Container registry image storage and bandwidth are free](https://docs.github.com/en/billing/concepts/product-billing/github-packages), with advance notice before a billing policy change. Do not treat the general private GitHub Packages allowance as an established GHCR image quota or assume a particular total image-storage limit. Inventory actual package visibility, registry usage and current policies before choosing a budget.

GitHub documents [container upload constraints](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry#troubleshooting), including a per-layer size limit and upload timeout. Package deletion and restoration also have [specific rules](https://docs.github.com/en/packages/learn-github-packages/deleting-and-restoring-a-package): for example, popular public package versions may require GitHub Support to delete, and restoration is conditional and time-limited. Verify the current rules before implementation.

## Proposed retention policy

1. Define an explicit support window for stable releases, including the latest release and a bounded number or age of previous releases. Decide whether release age, major/minor lines or an explicitly supported list is the primary rule. Set the values after measuring actual image sizes, release cadence and use.
2. Retain the complete qualified image set for each included release: every required image type and supported architecture, together with the release manifest. Keep a digest if **any** retained manifest refers to it, even when multiple releases or tags share it.
3. Protect in-progress release candidates separately from stable-release retention. Expire abandoned candidates only after a defined grace period and after confirming they are not referenced by a published or protected manifest.
4. Document when a release enters and leaves the window, which image variants are included, and what users should do when its images have expired. Retaining an image does not itself imply that the release receives security fixes.
5. Measure registry inventory and growth, including tags, digests, manifests and architecture variants. Estimate storage with shared layers and registry accounting in mind; summing nominal image sizes may overstate actual usage. Establish alert thresholds and revisit policy if GitHub terms or actual usage change.

## Release lookup and compatibility

- Resolve the manifest for the checkout's exact release version, rather than blindly selecting the latest. Validate version, input fingerprints, required image types, architecture and digests before pulling.
- Preserve digest pinning and provenance checks. A release-specific tag may aid discovery, but a mutable tag alone must not establish image identity.
- Define behavior for missing manifests, unsupported platforms, expired images, registry errors and provenance mismatches. Distinguish a deliberate, documented local build from a network or integrity failure; never silently substitute a different release's image.
- Test the compatibility of current and future checkouts. Assess old tags separately: their already-published resolver code is latest-only, so supporting them may require a documented workaround, a backport or a new patch release. Do not promise old releases will work unchanged until demonstrated.

## Safe cleanup design

- Enumerate the selected stable releases and validate every required manifest before calculating the union of protected digests. Include the latest release, all retained older releases and protected in-progress candidates.
- Inventory package versions and their tags and architecture manifests before making deletion decisions. Treat digest references, shared versions, multi-architecture relationships and tag aliases carefully.
- Fail closed on missing or malformed manifests, incomplete inventory, unexpected ownership, unknown references or API failures; do not delete from a partial view. Serialize or otherwise coordinate pruning and publication so a new release cannot lose images during a race.
- Start with a dry run that reports each retained and deletion candidate, the reason and expected effect. Validate the complete plan before any delete, limit permissions, record results and surface failures or GitHub deletion restrictions.
- Establish a recovery procedure and verify it against GitHub's current restoration rules. Do not rely on restoration as a substitute for protecting referenced images.
- Never prune an image merely because it is untagged if a protected release still references its digest.

## Delivery and acceptance criteria

1. Inventory current manifests, package versions, download patterns and image size; model several retention windows before selecting one.
2. Implement version-specific manifest resolution and document fallback and migration for older checkouts.
3. Change cleanup to calculate and validate the complete protected set, first in dry-run mode, then enable controlled cleanup after reviewing representative output.
4. Document the supported window, image variants, local-build option, storage monitoring and operational recovery.

Acceptance requires evidence that:

- The latest and at least one eligible older release retrieve their own manifests and pull the correct qualified PHP, Cypress and Playwright digests for each architecture declared supported.
- Release-specific input and provenance checks reject a mismatched or altered manifest; unsupported, expired and unavailable cases follow the documented behavior.
- Cleanup preserves all referenced and shared digests, handles release publication and interrupted workflows safely, and fails without deleting anything when its inventory or protected manifests cannot be validated.
- Candidate expiry and storage monitoring are tested against representative registry data; dry-run decisions are reviewable and repeatable.
- Existing Magento release qualification and installation checks still pass, and the final policy is documented with measured rationale.

## Open decisions

Retention count or duration; whether to preserve selected long-term releases; treatment of prereleases and interrupted candidates; storage and alert thresholds; how to support already-published versions; and the owner and cadence for policy review.
