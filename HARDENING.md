<!-- markdownlint-disable -->

# Hardening Report: getsentry--action-release/v3.9.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **getsentry--action-release/v3.9.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite step 'Run docker image' in action.yml pulls its container image by a mutable tag instead of a SHA256 digest: `uses: docker://ghcr.io/getsentry/action-release-image:3.9.1`. Whoever controls that tag can repoint it to a different image. Pin it by digest, e.g. `docker://ghcr.io/getsentry/action-release-image@sha256:<digest> # 3.9.1`. Both actions/setup-node references are already pinned to full commit SHAs.

Locations:

- `action.yml:193`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned the 'Run docker image' step to docker://ghcr.io/getsentry/action-release-image:3.9.1@sha256:899c435188b2ae63d22238de64ede7ef986f6e57a261373814dabcf48d3a24ce. The digest came from the registry, and the docker:// scheme and the tag are kept in the reference.

