---
type: Operations Guide
title: OpenWiki Wiki Maintenance Workflow
description: How the openwiki/ knowledge base is refreshed by the GitHub Actions caller workflow, covering its push, weekly schedule, and manual triggers, the paths-ignore loop guard, the openwiki concurrency group, least-privilege named secrets, and the boundary with the organization-owned reusable workflow pinned to v1.25.0.
tags: [openwiki, github-actions, ci, documentation, delivery]
openwiki:
  roles: [delivery, operations, repository]
  change_kinds: [ci-workflow, documentation-refresh, secret-scope]
  source_paths: [.github/workflows/openwiki-update.yml]
  symbols: [openwiki job, concurrency group openwiki, secrets block]
  test_paths: []
  invariants:
    - Pushes that only touch openwiki/** do not trigger a refresh.
    - Only the newest queued refresh survives; earlier runs are cancelled.
    - The reusable workflow is pinned to a full commit SHA and is not vendored in this repository.
    - The job passes only BEDROCK_API_KEY and PSD_AUTOMATION_APP_PRIVATE_KEY by name, never secrets: inherit.
  validation_commands: []
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:08:22.432Z
sources:
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:08:22.432Z" }
---

# OpenWiki Wiki Maintenance Workflow

The `openwiki/` directory is generated documentation. It is refreshed by a GitHub Actions workflow that wraps an organization-owned reusable workflow. This repository holds only the thin caller; the generation logic is not in this repository.

## When to consult this page

Consult this page when the wiki is stale, when a refresh does not run, or when changing the workflow triggers. Do not hand-edit generated pages as a routine fix. The OpenWiki block in the repository-root `AGENTS.md` tells agents to use OpenWiki retrieval just-in-time rather than preloading or enumerating the wiki at task start, and to refresh generated pages through the documented maintenance process. It also asks agents not to hand-edit generated OpenWiki pages unless explicitly asked; the preferred route is to change source code or docs so that the next refresh regenerates the pages.

## Trigger model

`.github/workflows/openwiki-update.yml` runs on three triggers:

- `push` to `main`, with `paths-ignore: openwiki/**`. The ignore is meant to stop the documentation pull request that the refresh opens and merges from retriggering the job. The commit that added the workflow records this as its reason; that rationale comes from the commit message and is not re-verified here.
- `schedule` every Monday at 08:00 UTC (`0 8 * * 1`).
- `workflow_dispatch` for manual runs.

The `paths-ignore` filter applies only to the `push` trigger. A `schedule` run or a manual dispatch starts the job regardless of which files changed. A push that touches both `openwiki/**` and any other path still starts a refresh, because the filter excludes a push only when every changed file matches it.

The job calls `PSD401/.github/.github/workflows/reusable-openwiki.yml`, pinned to commit `498efc8d277028669f871439e34e0a1998e8e61c` with the version comment `# v1.25.0`, with `base_branch: main`. It passes two secrets by name: `BEDROCK_API_KEY` (the model) and `PSD_AUTOMATION_APP_PRIVATE_KEY` (the GitHub App credential used to open and merge the documentation pull request). It does not use `secrets: inherit`. The [Claude review workflow](claude-review-workflow.md) applies the same narrowing to its single secret.

```mermaid
flowchart TD
    P["push to main"] --> F{"every changed file under openwiki/**?"}
    F -- yes --> X["no run"]
    F -- no --> R
    S["schedule: Monday 08:00 UTC"] --> R
    M["workflow_dispatch"] --> R
    R["openwiki job in concurrency group openwiki"] --> U["calls reusable-openwiki.yml @ 498efc8 (v1.25.0)"]
    U --> O["reusable workflow regenerates openwiki/ and opens docs pull request"]
```

Caption: the caller-side gating. The steps inside the reusable workflow are outside this repository.

## Concurrency

The workflow uses the concurrency group `openwiki` with `cancel-in-progress: true`. The group is shared by every trigger, so a scheduled run, a push-triggered run, and a manual run all compete for the same slot. When several merges land in a row, only the latest run continues, because the output of an earlier run is superseded anyway. The workflow's comment states that rationale.

## Permissions

The job requests `contents: write` and `pull-requests: write`. The inline comment notes that the calling repository must grant these, because the organization default token is read-only. The secrets block is the only other access the job receives; see [Trigger model](#trigger-model).

## Deliberate choices

- The reusable workflow is pinned to a full commit SHA with a `# v1.25.0` comment, not to `@main`. The current pin replaced `406c3d2` (v1.21.0), and the earlier pin, `1aa5f53` (v1.0.0), no longer appears in this caller. The commit message for `17c715e` describes the move from `@main` to SHA pins and the removal of the earlier `zizmor` suppressions; that history is not verifiable from this checkout. The policy, and the Dependabot update that moves the pin, are in [GitHub Actions pinning and Dependabot](action-pinning-and-dependabot.md).
- The caller contains no build steps. Changing how the wiki is generated, which model is used, or how pull requests are opened must happen in the reusable workflow, not here.
- Named secrets, not inheritance. Commit `e0ddb17` is described in its commit message as the change that stopped the job from receiving every organization and repository secret. That message is not verifiable from this checkout, but the current file matches it.

## What is not verifiable from this repository

The reusable workflow's steps, model choice, and pull-request handling are outside this repository. The commit that added the caller describes a first build from scratch that opens a docs-only pull request limited to `openwiki/`, but that behavior is stated only in the commit message. Treat it as historical context, not a verified contract of this repository. The release notes and contents of `v1.25.0` are likewise not available here.

## Invariants for future changes

- Keep `paths-ignore: openwiki/**` on the push trigger. Removing it would make each refresh trigger another refresh.
- Keep the concurrency group, so overlapping refresh runs are cancelled instead of queued.
- Do not add a `paths` filter that excludes source files, because the wiki must refresh when the hook or its tests change.
- Keep the two named secrets. Adding `secrets: inherit` would pass every organization and repository secret to the reusable workflow.

## Focused validation

There are no unit tests for the workflow. The narrowest check is a YAML review of `.github/workflows/openwiki-update.yml` and a manual `workflow_dispatch` run in the hosting platform after a change. Local validation is not defined for this repository.

## Related pages

- [Quickstart](../quickstart.md) explains how to use this wiki.
- [Design history](../architecture/design-history.md) records the rationale for the caller and its secret scoping, and marks commit-level history that cannot be verified in this checkout.
- [Claude review workflow](claude-review-workflow.md) is the third thin caller that uses the same SHA pinning policy.
- [Security scan workflow](security-scan-workflow.md) is the other organization-reusable caller in this repository.
- [GitHub Actions pinning and Dependabot](action-pinning-and-dependabot.md) explains how the shared SHA pin is kept current.
