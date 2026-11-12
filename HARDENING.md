<!-- markdownlint-disable -->

# Hardening Report: getsentry--action-release/v3.8.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **getsentry--action-release/v3.8.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The composite step 'Run docker image' points to a Docker image by a mutable tag instead of a sha256 digest: `uses: docker://ghcr.io/getsentry/action-release-image:3.8.0`. Pin it by digest, e.g. ghcr.io/getsentry/action-release-image@sha256:<digest> # 3.8.0.

Locations:

- `action.yml:178`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned docker://ghcr.io/getsentry/action-release-image:3.8.0 to @sha256:2439d9bf37ddf9737ac305d762f75df9500692ac43d409962c9dd10d8bd376f6, keeping docker:// scheme and tag inline.

