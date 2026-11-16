[← Roadmap](Roadmap)

**Status: Completed and released in [v1.9.4](https://github.com/MageLens/MageLens/releases/tag/v1.9.4)** — implemented in [PR #45](https://github.com/MageLens/MageLens/pull/45). The implementation extends prebuilt image availability beyond the latest release while allowing older images to be retired safely.

## Retention policy

The cleanup process protects images referenced by:

- The latest published release.
- Releases published within the last 90 days.
- The five most recently published releases.
- Explicitly pinned releases.

These rules are combined: a release is protected if it meets any of them. Protected manifests cover PHP, Cypress and Playwright images for their supported architectures. Shared digests remain protected while referenced by any protected manifest. Images created less than 14 days ago are also protected from deletion. Retaining images does not imply that an older MageLens release receives security fixes.

## Release lookup and installation

The updated resolver looks up the manifest for the checkout's own release and validates the version, supported platform, image inputs and digest before selecting an image. Unsupported or modified inputs can use a local source build. An intentionally expired manifest allows a source build; if a selected image disappears during installation, the installer rechecks the canonical manifest before falling back. Registry, authorization and provenance failures remain errors.

Historical release tags are unchanged: older installers that only look up the latest manifest do not automatically gain the new version-specific lookup or expiration behavior. Some images from early releases were already removed under the previous latest-only policy and are not restored by this change.

## Safe cleanup

Cleanup validates manifests, required protected digests, package ownership, candidate ages and the complete deletion plan before removing images. It preserves shared digests and uses narrowly scoped exceptions for known historical images already removed. Releases that can safely use the expiration protocol are marked expired before image deletion; their newly retired images receive an additional 14-day grace period. Interrupted retirement can resume only after validating the staged manifest and original backup. Historical active manifests without the supported expiration contract retain their images.

The workflow fails closed when required information cannot be validated. Explicit pins and older manifests without the expiration contract can extend retention beyond the basic window; the policy is not a fixed storage quota.

## Validation and rollout

PR #45 reports passing release-image and installer tests, including retirement recovery and installation regressions. The PR itself did not perform live GHCR cleanup. The implementation is included in v1.9.4; see the [pull request](https://github.com/MageLens/MageLens/pull/45) for implementation details and validation results.
