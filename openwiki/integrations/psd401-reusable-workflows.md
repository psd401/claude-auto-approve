---
type: Integration Guide
title: PSD401 Reusable Workflow Integration
description: How this repository's four GitHub Actions callers depend on organization-owned reusable workflows in PSD401/.github, covering the pinned references, the caller-grant permission rule, named secret passing, the Dependabot PR guard, the Dependabot cooldown exclusion, and the boundary beyond which reusable internals cannot be verified here.
tags: [github-actions, reusable-workflows, permissions, secrets, supply-chain, dependabot, integration]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:08:22.432Z
sources:
  - id: openwiki-source-79b37831c9c81206da1d88ec
    resource: repo://.github/dependabot.yml
  - id: openwiki-source-a2f4abc06f837a45024baadd
    resource: repo://.github/workflows/claude-review.yml
  - id: openwiki-source-0767dcdcf3570ba72e794f9b
    resource: repo://.github/workflows/dependabot-auto-merge.yml
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-2ec11422580d5c42b11b6396
    resource: repo://.github/workflows/security-scan.yml
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:08:22.432Z" }
---

# PSD401 Reusable Workflow Integration

This repository holds four thin GitHub Actions callers in `.github/workflows/`. Each one delegates its real work to a workflow in the organization repository `PSD401/.github`. The callers decide when a run starts, which token scopes the called job receives, and which named secrets are passed. The reusable workflows decide everything else, and they are not in this repository. This page is the shared contract for those four callers. The per-caller pages cover behavior in more depth: [Claude review workflow](../operations/claude-review-workflow.md), [Wiki maintenance](../operations/wiki-maintenance.md), [Security scan workflow](../operations/security-scan-workflow.md), and [GitHub Actions pinning and Dependabot](../operations/action-pinning-and-dependabot.md).

## When to consult this page

Consult this page when you change a `uses:` line, add or remove a permission or secret on a caller, change a Dependabot rule that affects `PSD401/.github` references, or investigate a run that fails with a permission error or a missing secret. Do not add review, scan, or wiki logic to a caller; that logic belongs in the reusable workflow.

## Caller inventory

| Caller | Triggers | Reusable workflow | Pin | Job permissions | Secrets passed by name |
|---|---|---|---|---|---|
| `claude-review.yml` | `pull_request` (`opened`, `synchronize`, `ready_for_review`, `reopened`); job skipped for `dependabot[bot]` | `reusable-claude-review.yml` | `599c4f15b9441b76f34bd20a8fbfc427517c3f7c` (`# v1.28.4`) | `contents: read`, `pull-requests: write`, `issues: read` | `BEDROCK_API_KEY` |
| `openwiki-update.yml` | `push` to `main` (ignores `openwiki/**`), weekly cron, `workflow_dispatch`; passes `base_branch: main` | `reusable-openwiki.yml` | `498efc8d277028669f871439e34e0a1998e8e61c` (`# v1.25.0`) | `contents: write`, `pull-requests: write` | `BEDROCK_API_KEY`, `PSD_AUTOMATION_APP_PRIVATE_KEY` |
| `security-scan.yml` | `pull_request`, `push` to `main`, weekly cron, `workflow_dispatch` | `reusable-security-scan.yml` | `498efc8d277028669f871439e34e0a1998e8e61c` (`# v1.25.0`) | `contents: read` | none |
| `dependabot-auto-merge.yml` | `pull_request`; job runs only when the PR author is `dependabot[bot]`; passes `merge_method: squash` and `psd_reusable_pins: true` | `reusable-dependabot-auto-merge.yml` | `498efc8d277028669f871439e34e0a1998e8e61c` (`# v1.25.0`) | `contents: write`, `pull-requests: write` (workflow-level `permissions: {}`) | none |

Three of the four callers share one pin, and `claude-review.yml` is pinned separately at a newer release. Each pin is a full commit SHA with a same-line version comment. No `uses:` line in `.github/workflows` points at `@main` or at a bare tag.

```mermaid
flowchart LR
  CR["claude-review.yml"] --> RCR["reusable-claude-review.yml @ 599c4f1 (v1.28.4)"]
  OW["openwiki-update.yml"] --> ROW["reusable-openwiki.yml @ 498efc8 (v1.25.0)"]
  SS["security-scan.yml"] --> RSS["reusable-security-scan.yml @ 498efc8 (v1.25.0)"]
  DA["dependabot-auto-merge.yml"] --> RDA["reusable-dependabot-auto-merge.yml @ 498efc8 (v1.25.0)"]
```

Caption: the four caller-to-reusable edges. The reusable workflows are outside this repository.

## The caller-grant rule

A called workflow runs with a token whose scopes cannot exceed the grants its caller sets on the calling job. The callers document this in their own comments, so the rule is not inferred from GitHub defaults alone:

- `claude-review.yml` grants `pull-requests: write` with the comment "the reusable posts the review; caller must grant". The review comment is written with the job's own token, so without this grant the reusable cannot post it. The caller also grants `contents: read` and `issues: read`. The grant is on the caller, not inside the reusable.
- `openwiki-update.yml` grants `contents: write` with the comment "caller must grant; org default token is read-only", and `pull-requests: write` alongside it. The organization default token is read-only, so the reusable's token gets write scopes only if this caller grants them.
- `dependabot-auto-merge.yml` sets `permissions: {}` at workflow level and requests `contents: write` and `pull-requests: write` at job level. The same rule applies: the reusable can use these write scopes only because the caller grants them. The reusable's exact calls are not visible here.

Practical consequence: when a reusable needs a new write scope, the grant must be added to the caller's job. A reusable change alone cannot widen the token. Scopes are set per job, not per workflow, so keep each grant on the job that needs it.

## Named secret passing

The callers pass secrets by name. None of the four uses `secrets: inherit`, which would hand the called workflow every organization and repository secret.

- `BEDROCK_API_KEY` is passed by `claude-review.yml` and `openwiki-update.yml`. The caller files do not say what the reusables do with it; that is inside the reusable workflows.
- `PSD_AUTOMATION_APP_PRIVATE_KEY` is passed only by `openwiki-update.yml`. The caller file names it but does not explain its use; the purpose is not verifiable here.
- `security-scan.yml` and `dependabot-auto-merge.yml` declare no `secrets:` block.

To give a reusable a new secret, add the name explicitly to the caller's `secrets:` block. Do not restore `secrets: inherit`.

## Dependabot PR guard

Dependabot-triggered runs cannot read the `BEDROCK_API_KEY` Actions secret. `claude-review.yml` therefore gates its job with `if: github.actor != 'dependabot[bot]'`, and its comment says Dependabot PRs are not reviewed for that reason. Passing a named secret into a Dependabot run would fail it, so the job is skipped instead.

The other callers differ by design:

- `security-scan.yml` runs on Dependabot pull requests with no secrets, so it needs no guard.
- `dependabot-auto-merge.yml` runs only for Dependabot pull requests, and its gate is the pull request author (`github.event.pull_request.user.login`), not the actor. It passes no secrets.
- `openwiki-update.yml` never runs on pull requests, so Dependabot runs do not reach it.

## Dependabot cooldown exclusion

`.github/dependabot.yml` monitors `github-actions` weekly with `cooldown.default-days: 7`, so a newly released version of any other action waits a week before Dependabot proposes it. The `cooldown.exclude` entry `"PSD401/.github/*"` removes that wait for the organization's own reusable workflows. That is why a `PSD401/.github` reusable bump opens as soon as Dependabot sees it.

The file comment records the basis: the organization's reusables skip the cooldown under `standards/04` rule 4, and the entry was decided by a staff member on 2026-12-17. The standard text is not in this checkout.

Dependabot names each organization reusable `PSD401/.github/.github/workflows/<file>.yml` and matches the exclude pattern case-sensitively. The pattern must use the same owner casing as the `uses:` lines (`PSD401`). If the casing differed, the exclusion would silently stop matching and the 7-day wait would apply to organization reusables.

The repository does not record which Dependabot bumps for reusable workflows were merged, so a pin in a caller file is the only authoritative record of the version in use.

## Auto-merge gate

The header of `dependabot-auto-merge.yml` states the intended scope: auto-merge is enabled only when every update in the pull request is a patch to a development dependency, or a patch or minor bump of the shared `PSD401/.github` workflows. Every other Dependabot pull request waits for a person. The classification is performed inside `reusable-dependabot-auto-merge.yml`, which is not in this repository, so the header is the only local statement of the rule.

## Boundary: what cannot be verified here

The four reusable workflows are not vendored in this repository. Their steps, the contents of releases `v1.28.4` and `v1.25.0`, the update-classification rule, and the secrets each one reads internally cannot be checked here. What the repository does establish is:

- which reusable workflow each caller references and at which commit,
- which token scopes and named secrets each caller grants,
- when each caller runs.

Some existing operations pages list older pins: `406c3d2a3881c95086e2b92981b95992e78344d8` (`# v1.21.0`) for three callers and `fee7c33b6f3f1d4cb522d9a1241862da643d3874` (`# v1.23.0`) for auto-merge. Those values do not appear in the current caller files. The table above and the workflow files are authoritative.

## Invariants for future changes

- Every external `uses:` reference stays a full 40-character SHA with a same-line version comment. Do not use `@main` or a bare tag.
- Write scopes are granted on the calling job for exactly what the reusable needs. Do not rely on the org default token.
- Secrets are passed by name. Do not add `secrets: inherit`.
- The `dependabot[bot]` guard on `claude-review.yml` stays in place, so Dependabot runs never receive `BEDROCK_API_KEY`.
- The `cooldown.exclude` pattern keeps the owner casing used in `uses:` lines.
- When you bump a pin, update the SHA and the version comment together. The shared pin and the auto-merge pin are separate values.

## Focused validation

There are no tests or local build for these callers. Read-only checks:

- `grep -rn 'uses:' .github/workflows` lists each reusable reference; each line must show a full SHA and a version comment.
- `grep -rn '@main' .github/workflows` and `grep -rn 'inherit' .github/workflows` should print nothing.
- Review each caller's `permissions:` and `secrets:` blocks against the table above.

Behavior is confirmed only on the hosting platform, by a run of the owning caller.

## Related pages

- [Architecture overview](../architecture/overview.md) lists the workflow files as repository components.
- [Design history](../architecture/design-history.md) records the workflow and pinning decisions and marks commit-level history that cannot be verified in this checkout.
- [GitHub Actions pinning and Dependabot](../operations/action-pinning-and-dependabot.md) owns the pin policy and the Dependabot configuration.
- [Claude review workflow](../operations/claude-review-workflow.md), [Wiki maintenance](../operations/wiki-maintenance.md), and [Security scan workflow](../operations/security-scan-workflow.md) describe the individual callers.
- [Quickstart](../quickstart.md) explains how to use this wiki.
