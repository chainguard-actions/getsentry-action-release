<!-- markdownlint-disable -->

# Hardening Report: getsentry--action-release/v3.9.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **getsentry--action-release/v3.9.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite step 'Run docker image' uses a Docker image by a mutable tag, not an immutable digest: `uses: docker://ghcr.io/getsentry/action-release-image:3.9.0`. Pin it to an image digest, e.g. `docker://ghcr.io/getsentry/action-release-image@sha256:<digest> # 3.9.0`. Both actions/setup-node references are already pinned to a full commit SHA.

Locations:

- `action.yml:200`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned the Docker image in the 'Run docker image' step to its digest, keeping the docker:// scheme and the tag: docker://ghcr.io/getsentry/action-release-image:3.9.0@sha256:a213ae0af9fd01cbdba978dea7dd0931c8f650ac04006f730eaa30089b811af4. The digest came from a registry lookup, not a guess. Nothing was run to test the change.

