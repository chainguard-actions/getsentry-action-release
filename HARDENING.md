<!-- markdownlint-disable -->

# Hardening Report: getsentry--action-release/v3.9.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **getsentry--action-release/v3.9.2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has a composite step that points at a Docker image by a mutable tag, not by an immutable sha256 digest: `uses: docker://ghcr.io/getsentry/action-release-image:3.9.2`. Anyone who can push to that tag can change the image this step runs. To fix it, pin the image by digest, e.g. `docker://ghcr.io/getsentry/action-release-image@sha256:<digest> # 3.9.2`. Both actions/setup-node references are already pinned to full commit SHAs.

Locations:

- `action.yml:193`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned docker://ghcr.io/getsentry/action-release-image:3.9.2 to its digest (sha256:1520fa07...7add), keeping the docker:// scheme and the tag inline.

