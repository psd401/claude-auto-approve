---
type: Architecture Overview
title: Architecture Overview
description: System-level map of the claude-auto-approve PermissionRequest hook, its runtime components (hook script, settings.json rule source, permissions.log audit trail, test harness) and the four GitHub Actions callers that surround the repository, with the runtime request sequence.
tags: [architecture, overview, claude-code, permission-hook, bash, github-actions]
openwiki:
  roles: [architecture, repository]
  change_kinds: [architecture-overview]
  source_paths: [auto-approve-safe.sh, test-auto-approve.sh, README.md, LICENSE, .github/workflows/openwiki-update.yml, .github/workflows/security-scan.yml, .github/workflows/claude-review.yml, .github/workflows/dependabot-auto-merge.yml, .github/dependabot.yml]
  symbols: [auto-approve-safe.sh, test-auto-approve.sh]
  test_paths: [test-auto-approve.sh]
  invariants:
    - The repository ships one runtime artifact: a bash script invoked per permission request.
    - Rules live in the user's settings.json, not in this repository.
  validation_commands: ["./test-auto-approve.sh"]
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
  - id: openwiki-source-4ebded89f06232d9c55cab35
    resource: repo://auto-approve-safe.sh
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-986bc1e45e74e27804a1c65e
    resource: repo://test-auto-approve.sh
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:08:22.432Z" }
---

# Architecture Overview

`claude-auto-approve` is a single-purpose tool: a Claude Code `PermissionRequest` hook. It auto-approves permission prompts that the user's own deny and ask rules do not block, so subagents and long workflows are not stuck on false-positive heuristics. The repository is small: one runtime script, one test script, a README, a license, and four GitHub Actions callers in `.github/`. Only the script runs on a user's machine. The callers run in GitHub Actions and maintain the repository.

## When to consult this page

Start here to understand how the pieces connect, then go to the page for the component you are changing. Use [Quickstart](../quickstart.md) to route a specific task.

## Runtime components

These parts take part in every permission decision on a user's machine.

| Component | Role | Detailed page |
|---|---|---|
| `auto-approve-safe.sh` | The hook. Reads one request JSON on stdin and prints either an allow decision or nothing. | [Hook decision flow](hook-decision-flow.md) |
| Deny and ask rules in `settings.json` | Owned by the user. The sole source of what is blocked. The hook reads them on every invocation. | [Rule matching](../domain/rule-matching.md) |
| `permissions.log` | JSONL audit trail. Each auto-approval appends one entry. | [Audit log](../domain/audit-log.md) |
| `test-auto-approve.sh` | Development harness. Runs the hook with mock JSON and checks stdout and the log file. It is not part of the installed runtime. | [Test suite](../testing/test-suite.md) |
| README installation steps | The only install mechanism: copy the script and register the hook in `settings.json`. There is no package. | [Installation and configuration](../operations/installation-and-configuration.md) |

The history that explains the current guards is in [Design history](design-history.md).

## Runtime relationship

Claude Code invokes the hook for each `PermissionRequest`. The hook has no state of its own. It resolves the settings and log paths from `CLAUDE_SETTINGS` and `CLAUDE_PERMISSIONS_LOG`, falling back to `~/.claude/settings.json` and `~/.claude/permissions.log`. It reads the rules at that moment, so edits to `settings.json` apply to the next request without restarting anything. Only an approval produces a log entry.

```mermaid
sequenceDiagram
  participant CC as Claude Code
  participant Hook as Hook script
  participant Settings as settings.json
  participant Log as permissions.log
  CC->>Hook: PermissionRequest JSON on stdin
  alt Input unusable or tool excluded
    Hook-->>CC: No output, normal prompt
  else Input usable
    Hook->>Settings: Read and validate settings
    alt Settings missing or invalid JSON
      Hook-->>CC: No output, normal prompt
    else Settings valid
      Hook->>Settings: Read deny and ask rules
      alt A deny or ask rule matches
        Hook-->>CC: No output, normal prompt
      else No rule matches
        Hook-->>CC: Allow decision JSON
        Hook->>Log: Append JSONL audit entry
      end
    end
  end
```

Caption: the request and response path between Claude Code, the hook script, the settings.json rule source, and the permissions.log audit file, following the early exits in `auto-approve-safe.sh`.

The diagram shows the two outcomes that matter to a reader. Any early exit, a rule match, or a runtime error produces no stdout, so Claude Code shows the normal prompt. The script sets `trap 'exit 0' ERR` after `set -euo pipefail`, so an unexpected failure also ends silently. The allow JSON is printed before the log append. A failed append is ignored, so the approval still stands without a log line.

## Key constraints

- The hook is stateless. Each invocation reads its input and settings afresh; nothing is cached between requests.
- The hook can only withhold approval. It never emits a deny, so enforcement of user rules is always the normal prompt.
- A missing or unparseable settings file falls back to the prompt rather than approving with empty rule sets.
- Runtime dependencies are `jq` and bash 4+, both listed in [Installation and configuration](../operations/installation-and-configuration.md).

## CI callers around the repository

The four workflows in `.github/workflows/` are not part of the hook. They do not run when a user uses the hook. They are callers that delegate to reusable workflows in the external `PSD401/.github` repository. Those reusable workflows are external and unvendored: their code is not in this repository, and this repository pins each one to a commit SHA with a version comment. Changes to that behavior happen outside this repository.

| Caller | Trigger and scope | Reusable workflow (external) | Detailed page |
|---|---|---|---|
| `openwiki-update.yml` | Push to `main` unless every changed file is under `openwiki/**`, weekly Monday schedule (08:00 UTC), manual dispatch. Grants `contents: write` and `pull-requests: write`. Shares one `openwiki` concurrency group with cancel-in-progress. | `reusable-openwiki.yml` at `498efc8d…` (v1.25.0) | [Wiki maintenance](../operations/wiki-maintenance.md) |
| `security-scan.yml` | Pull requests, push to `main`, weekly Monday schedule (09:00 UTC), manual dispatch. Read-only `contents` at workflow and job level. Passes no secrets. | `reusable-security-scan.yml` at `498efc8d…` (v1.25.0) | [Security scan workflow](../operations/security-scan-workflow.md) |
| `claude-review.yml` | Pull request `opened`, `synchronize`, `ready_for_review`, `reopened`. Skipped for `dependabot[bot]` actors. Grants `contents: read`, `pull-requests: write` and `issues: read`; no `id-token` grant. | `reusable-claude-review.yml` at `599c4f15…` (v1.28.4) | [Claude review workflow](../operations/claude-review-workflow.md) |
| `dependabot-auto-merge.yml` | Pull requests authored by `dependabot[bot]`. Grants `contents: write` and `pull-requests: write`, and calls the reusable with `merge_method: squash` and `psd_reusable_pins: true`. The reusable decides which updates qualify for auto-merge; other Dependabot PRs wait for a person. | `reusable-dependabot-auto-merge.yml` at `498efc8d…` (v1.25.0) | [Action pinning and Dependabot](../operations/action-pinning-and-dependabot.md) |

The claude-review caller pins a newer reusable (v1.28.4) than the other three (v1.25.0). Each pin is a full commit SHA with a version comment, so the version must be read from the file, not from this table alone.

`.github/dependabot.yml` is not a workflow. It configures a weekly `github-actions` update check with a 7-day default cooldown. It excludes `PSD401/.github/*` from that cooldown, so updates to the org's own reusable workflows are not delayed. The SHA pins in the four callers are refreshed by this check. The same page covers this file.

Two callers pass repository secrets through to the reusable workflows: `openwiki-update.yml` passes `BEDROCK_API_KEY` and `PSD_AUTOMATION_APP_PRIVATE_KEY`, and `claude-review.yml` passes `BEDROCK_API_KEY`. Nothing in `.github/workflows/` runs `test-auto-approve.sh`, so the harness is a local validation step.

## Repository layout

```text
auto-approve-safe.sh                         hook runtime (single file)
test-auto-approve.sh                         test harness (66 checks)
README.md                                    user documentation: install, rules, log format
LICENSE                                      MIT
.github/workflows/openwiki-update.yml        wiki refresh caller
.github/workflows/security-scan.yml          org security scan caller
.github/workflows/claude-review.yml          org advisory Claude review caller
.github/workflows/dependabot-auto-merge.yml  Dependabot auto-merge caller
.github/dependabot.yml                       weekly Dependabot updates for pinned Actions refs
openwiki/                                    this knowledge base (generated)
```

There is no build, package, or generated-code step. The only validation is the test harness and bash syntax checking.

## Related pages

- [Hook decision flow](hook-decision-flow.md) is the first page to read for runtime changes.
- [Design history](design-history.md) explains why the guards are ordered the way they are.
- [Rule matching](../domain/rule-matching.md) covers how deny and ask patterns are evaluated.
- [Audit log](../domain/audit-log.md) covers the `permissions.log` entry format.
- [Test suite](../testing/test-suite.md) covers the harness cases.
