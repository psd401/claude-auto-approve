---
type: Operations Guide
title: GitHub Actions Pinning, Dependabot, and Auto-Merge
description: How every GitHub Actions uses reference in this repository's workflows is pinned to a full commit SHA with a version comment, how the github-actions Dependabot entry keeps those pins current with a 7-day cooldown that excludes the organization's own `PSD401/.github` reusable workflows, and how the Dependabot auto-merge caller enables squash auto-merge for qualifying Dependabot pull requests. Use when changing a uses line, bumping a reusable workflow, or handling a Dependabot pull request.
tags: [github-actions, supply-chain, ci, delivery, operations, dependabot, auto-merge]
openwiki:
  roles: [delivery, operations]
  change_kinds: [dependency-pinning, ci-workflow]
  source_paths: [.github/dependabot.yml, .github/workflows/claude-review.yml, .github/workflows/dependabot-auto-merge.yml, .github/workflows/openwiki-update.yml, .github/workflows/security-scan.yml]
  symbols: [uses reference, package-ecosystem github-actions, cooldown default-days, cooldown exclude, PSD401/.github/*, merge_method squash, psd_reusable_pins]
  test_paths: []
  invariants:
    - Every uses reference in .github/workflows is a full 40-character commit SHA followed by a same-line version comment.
    - No uses reference points at @main, and no zizmor unpinned-uses suppression remains.
    - Dependabot checks github-actions weekly and waits 7 days before proposing an update, except for PSD401/.github reusable workflows, which the cooldown.exclude entry "PSD401/.github/*" exempts.
    - The github-actions Dependabot entry is kept; without it the pins stop receiving updates.
  validation_commands: ["grep -rn 'uses:' .github/workflows", "grep -rn '@main' .github/workflows"]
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
generated: { by: "openwiki/0.7.2", at: "2026-12-21T08:08:30.348Z" }
verified:
  - by: openwiki/0.7.2
    at: 2026-12-21T08:08:30.348Z
---

# GitHub Actions Pinning, Dependabot, and Auto-Merge

Every external `uses:` reference in this repository's workflows is pinned to a full commit SHA with a `# vX.Y.Z` comment on the same line. A single `github-actions` entry in Dependabot configuration proposes the bumps that move those pins. A fourth caller, `dependabot-auto-merge.yml`, turns on squash auto-merge for qualifying Dependabot pull requests. The pinning policy is cited in `.github/dependabot.yml` as `psd-dev-standards` `standards/06` section 4 (Pinning). The change that introduced the SHA pins is commit `17c715e` ("ci: pin every GitHub Actions uses: ref to a commit SHA"), as recorded in the commit message.

## When to consult this page

Consult this page when you change any `uses:` line, when a reusable workflow needs a new version, when the Dependabot configuration changes, or when a Dependabot pull request touches `.github/workflows/`. Do not return a reference to `@main` as a shortcut. The three reusable-workflow callers are described in [Claude review workflow](claude-review-workflow.md), [Security scan workflow](security-scan-workflow.md), and [Wiki maintenance](wiki-maintenance.md).

## Current pins

Four `uses:` lines exist in `.github/workflows`. Three call organization-owned reusable workflows in `PSD401/.github` at one shared SHA. The auto-merge caller calls a different reusable workflow at its own SHA, so it is not part of the shared pin.

| Caller | Pinned reference | Pin |
|---|---|---|
| `.github/workflows/claude-review.yml` | `reusable-claude-review.yml` | `406c3d2a3881c95086e2b92981b95992e78344d8 # v1.21.0` |
| `.github/workflows/openwiki-update.yml` | `reusable-openwiki.yml` | `406c3d2a3881c95086e2b92981b95992e78344d8 # v1.21.0` |
| `.github/workflows/security-scan.yml` | `reusable-security-scan.yml` | `406c3d2a3881c95086e2b92981b95992e78344d8 # v1.21.0` |
| `.github/workflows/dependabot-auto-merge.yml` | `reusable-dependabot-auto-merge.yml` | `fee7c33b6f3f1d4cb522d9a1241862da643d3874 # v1.23.0` |

The three review, wiki, and scan callers were earlier pinned to release `v1.0.0` (SHA `1aa5f53`), and the older commit message says that pin matched the code `@main` ran on 2026-10-21. That older pin no longer appears in the tree, so the current SHAs have replaced it. The repository does not record the Dependabot pull request or manual edit that moved them.

The reusable workflow files are not in this repository, so their contents at any of these SHAs cannot be verified here.

## Dependabot configuration

`.github/dependabot.yml` has one update entry:

- `package-ecosystem: github-actions` with `directory: /`, so Dependabot scans the workflow files at the repository root.
- `schedule.interval: weekly`.
- `cooldown.default-days: 7`, so a newly released version of any other action is proposed only after it has been published for a week.
- `cooldown.exclude: ["PSD401/.github/*"]`, which exempts the organization's own reusable workflows from the 7-day wait.

The file comment gives the rationale: the organization's own `PSD401/.github` reusables skip the cooldown under `standards/04` rule 4, while all other actions keep `default-days: 7`. So a new `PSD401/.github` release can be proposed as soon as Dependabot sees it, while a release of any other action waits a week.

Dependabot names each organization reusable as `PSD401/.github/.github/workflows/<file>.yml`, and it matches the exclude pattern case-sensitively. The pattern therefore uses the same owner casing as the `uses:` lines (`PSD401`). If the owner were written with different casing, the pattern would not match those names and the 7-day cooldown would apply to the organization's reusables.

Dependabot proposes the version bumps that move each SHA pin in the workflow files. Those bumps are the route by which updates from the organization's reusable workflows reach this repository. No other update entry (for example, a second ecosystem or a grouping rule) exists in the file.

## Dependabot auto-merge caller

`.github/workflows/dependabot-auto-merge.yml` is the only workflow that acts on Dependabot pull requests by enabling merge. Its behavior, read from the file:

- **Trigger and gate.** It runs on `pull_request`. The job runs only when `github.event.pull_request.user.login` is `dependabot[bot]`, so pull requests from any other author skip it.
- **Permissions.** The workflow sets `permissions: {}` at the top level, so the default is no permissions. The job requests `contents: write` and `pull-requests: write`, which the reusable workflow needs to enable auto-merge.
- **Inputs.** The caller passes `merge_method: squash` and `psd_reusable_pins: true` to the reusable workflow. The header comment says the method must be one this repository allows (`merge`, `squash`, or `rebase`).
- **Intended scope.** The header comment says auto-merge is turned on only when every update in the pull request is a patch to a development dependency, or a patch or minor bump of the shared workflows in `PSD401/.github`, citing `standards/04-security.md` rule 4. Every other Dependabot pull request waits for a person. GitHub merges an enabled pull request once its required checks pass.

The classification of which updates qualify is performed inside `reusable-dependabot-auto-merge.yml` in `PSD401/.github`, which is not vendored here. This repository's evidence for the qualifying rule is therefore the caller's header comment, not the reusable code.

```mermaid
flowchart TD
    A[Dependabot opens or updates a pull request] --> B{Claude Review job}
    A --> C{Dependabot auto-merge job}
    A --> D[Security Scan runs]
    B -->|actor is dependabot bot| B1[Skipped by if guard]
    C -->|PR author is dependabot bot| C1[Reusable workflow classifies the update]
    C1 -->|qualifying patch or minor bump| C2[Squash auto-merge enabled]
    C1 -->|other update| C3[Waits for a person]
    C2 --> E[GitHub merges after required checks pass]
    D --> D1[Runs with no actor guard]
```

## Interaction with the other callers on Dependabot pull requests

The three other callers treat Dependabot pull requests differently, and the difference is deliberate:

- `claude-review.yml` has the job-level guard `github.actor != 'dependabot[bot]'`. Its comment explains that a Dependabot-triggered caller cannot grant `id-token: write` to the reusable workflow, which produces `startup_failure`. The reusable workflow also guards itself, and both guards are required.
- `security-scan.yml` has no actor guard and triggers on every `pull_request`, so it runs on Dependabot pull requests.
- `openwiki-update.yml` is triggered by pushes to `main`, a weekly schedule, and manual dispatch, not by pull requests.

Note that the auto-merge job keys on the pull request author (`github.event.pull_request.user.login`), while the Claude review job keys on the triggering actor (`github.actor`). Changing one key does not change the other.

## Why the pins replaced `@main`

The commit message gives the reasoning. A reference to `@main` runs whatever is on that branch at the moment a workflow starts. Any merge into the organization's reusable workflows therefore ran immediately in this repository, with the permissions and secrets that this repository grants its callers. A pinned SHA makes each change to the reusable code an explicit, reviewable pull request. The earlier `zizmor: ignore[unpinned-uses]` comments existed only to silence the scanner's finding about `@main`, so they were removed with the references.

The commit message also records an external dependency: the organization security-scan reusable workflow will fail any unpinned `uses:` reference once its next release lands, and the org setting `sha_pinning_required` is being turned on. Both are stated in the commit message, not verified in this repository.

## Invariants for future changes

- Keep each external `uses:` reference as a 40-character SHA with a same-line version comment. The comment is what a reader uses to see which release is pinned.
- Do not reintroduce `@main`, a tag without a SHA, or `zizmor` suppressions for `unpinned-uses`.
- When you bump a pin by hand, update the SHA and its version comment together. Check that the three review, wiki, and scan callers still agree on the reusable workflow version, and that the auto-merge caller's separate pin is intentional.
- Keep the github-actions Dependabot entry. Without it, the pins stop receiving updates.
- Keep the `cooldown.exclude` entry `"PSD401/.github/*"` with the owner written exactly as the `uses:` lines write it. Do not add exclusions for third-party actions; they keep the 7-day cooldown.
- Keep the auto-merge caller's author gate and its `contents: write` and `pull-requests: write` request scoped to the job, not the workflow.

## Focused validation

There are no tests or local build for workflow files. Use these read-only checks:

- `grep -rn 'uses:' .github/workflows` lists every external reference; each line must show a 40-character SHA and a version comment.
- `grep -rn '@main' .github/workflows` should print nothing.

The Dependabot configuration is validated by the hosting platform. After a change, check the Dependabot section of the repository's Actions or security settings for parse errors. A full workflow run is the only proof that a pinned reference resolves, and it belongs to the owning caller's page.

## Evidence limits

- The contents of the reusable workflows in `PSD401/.github`, including `reusable-dependabot-auto-merge.yml` and the update-classification rule, are not in this repository. The auto-merge scope is taken from the caller's header comment.
- The organization standard and the `sha_pinning_required` rollout are cited only from commit messages and comments.
- The quickstart [backlog](../quickstart.md#backlog) tracks the reusable workflow internals as evidence-blocked.

## Related pages

- [Claude review workflow](claude-review-workflow.md) pins its reusable review workflow and grants `id-token: write`.
- [Security scan workflow](security-scan-workflow.md) pins its reusable scan workflow and grants read-only permission.
- [Wiki maintenance](wiki-maintenance.md) pins its reusable OpenWiki workflow and limits its secrets to two named values.
- [Architecture overview](../architecture/overview.md) lists the workflow files and Dependabot config as repository components.
- [Design history](../architecture/design-history.md) records the workflow additions that this policy now governs.
