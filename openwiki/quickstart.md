---
type: Quickstart
title: claude-auto-approve Wiki Quickstart
description: Entry point for the claude-auto-approve knowledge base; a Claude Code PermissionRequest bash hook that auto-approves prompts unless user deny or ask rules match, with task routing to source files, symbols, tests, validation commands, and the GitHub Actions caller and PSD401 reusable-workflow pages.
tags: [quickstart, overview, routing, claude-code, permission-hook, github-actions, reusable-workflows]
openwiki:
  roles: [repository, architecture]
  change_kinds: [navigation]
  source_paths: [auto-approve-safe.sh, test-auto-approve.sh, README.md, .github/workflows/claude-review.yml, .github/workflows/dependabot-auto-merge.yml, .github/workflows/openwiki-update.yml, .github/workflows/security-scan.yml, .github/dependabot.yml]
  symbols: [auto-approve-safe.sh, test-auto-approve.sh]
  test_paths: [test-auto-approve.sh]
  invariants:
    - The hook prints an allow decision or nothing; it never prints a deny.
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
  - id: openwiki-source-986bc1e45e74e27804a1c65e
    resource: repo://test-auto-approve.sh
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:08:22.432Z" }
---

# claude-auto-approve Wiki Quickstart

`claude-auto-approve` is a [Claude Code](https://code.claude.com) `PermissionRequest` hook written in bash. Claude Code runs it whenever a tool asks for permission. It prints an allow decision, which suppresses the prompt, unless the request matches a `deny` or `ask` entry in the user's `~/.claude/settings.json`. In that case it prints nothing and the normal prompt appears. Every approval is appended to a JSONL audit log. The point of the design is to unblock subagents, which cannot be answered by a parent agent, without using `dangerouslySkipPermissions`.

The repository is intentionally small: one runtime script (`auto-approve-safe.sh`), one test harness (`test-auto-approve.sh`), a README, the MIT license, and four GitHub Actions callers in `.github/workflows/` that delegate their work to reusable workflows in the organization repository `PSD401/.github`. One of those callers refreshes this wiki.

## How this wiki is organized

- **Architecture**: [Overview](architecture/overview.md) for the component map and runtime sequence; [Hook decision flow](architecture/hook-decision-flow.md) for the decision pipeline, fail-safe paths, and output contract; [Design history](architecture/design-history.md) for why each guard and workflow decision exists.
- **Domain**: [Deny and ask rule matching](domain/rule-matching.md) for Bash globs, file-path regexes, cross-tool rules, and verified gaps; [Audit log](domain/audit-log.md) for the `permissions.log` schema and write semantics.
- **Integrations**: [PSD401 reusable workflow integration](integrations/psd401-reusable-workflows.md) for the shared contract of the four callers: pinned references, caller-granted permissions, named secret passing, and the boundary where reusable internals cannot be verified here.
- **Operations**: [Installation and configuration](operations/installation-and-configuration.md) for setup, environment overrides, and log retention; [Wiki maintenance](operations/wiki-maintenance.md) for the OpenWiki refresh workflow; [Security scan workflow](operations/security-scan-workflow.md) and [Claude review workflow](operations/claude-review-workflow.md) for the other two reusable-workflow callers; [GitHub Actions pinning and Dependabot](operations/action-pinning-and-dependabot.md) for the SHA pin policy, the Dependabot `github-actions` 7-day cooldown and its `PSD401/.github/*` exclusion for the organization's own reusable workflows, and the Dependabot auto-merge caller (`.github/workflows/dependabot-auto-merge.yml`).
- **Testing**: [Test suite](testing/test-suite.md) for the harness, behavior matrix, environment dependencies, and quiet commands.

## Task routing

Use this table to go from an intent to the first file, symbol, and test. Start with the page, then open the listed source.

| Change area or intent | Wiki page | Entry points | Important symbols | Focused tests (section headers) | Minimal validation |
|---|---|---|---|---|---|
| Decision flow, early exits, allow output, fallbacks | [Hook decision flow](architecture/hook-decision-flow.md) | `auto-approve-safe.sh` | `TOOL_NAME`, `BLOCKED`, `trap 'exit 0' ERR` | "Malformed input", "Missing settings.json", "Malformed settings.json" | `./test-auto-approve.sh` |
| Bash deny or ask matching | [Rule matching](domain/rule-matching.md) | `auto-approve-safe.sh` rule loop | `ALL_BLOCK_RULES`, `RULE_PATTERN`, `[[ "$TOOL_INPUT" == $RULE_PATTERN ]]` | "Bash: should prompt (deny rules)", "Bash: should prompt (ask rules)", "Bash glob edge cases (TEST-005)" | `./test-auto-approve.sh` |
| File-path globstar and Read/Write/Edit cross-application | [Rule matching](domain/rule-matching.md) | `auto-approve-safe.sh` | `glob_to_regex`, `FILE_PATH_TOOLS` | "glob_to_regex edge cases via file paths (TEST-003)", "Cross-tool isolation (TEST-006)" | `./test-auto-approve.sh` |
| Support input extraction for a new tool | [Hook decision flow](architecture/hook-decision-flow.md) | `TOOL_NAME` if-chain in `auto-approve-safe.sh` | `TOOL_INPUT` | "Other tools: should approve", "Empty command/file_path (TEST-009, TEST-010)" | `./test-auto-approve.sh` |
| Whitespace or bypass hardening for Bash | [Rule matching](domain/rule-matching.md) | `sed` trim in `auto-approve-safe.sh` | `TOOL_INPUT` | "Bash: should prompt (whitespace bypass prevention, SEC-001)" | `./test-auto-approve.sh` |
| Audit log schema, truncation, or retention | [Audit log](domain/audit-log.md) | log block at end of `auto-approve-safe.sh` | `LOG_FILE`, `TRUNCATED_INPUT`, `TS` | "Log file verification (TEST-008)" | `./test-auto-approve.sh` |
| Install steps, settings wiring, env overrides | [Installation and configuration](operations/installation-and-configuration.md) | `README.md`, `auto-approve-safe.sh` | `SETTINGS`, `CLAUDE_SETTINGS`, `CLAUDE_PERMISSIONS_LOG` | "Valid settings with no deny/ask keys" | `bash -n auto-approve-safe.sh` |
| Test harness helpers or adding cases | [Test suite](testing/test-suite.md) | `test-auto-approve.sh` | `assert_approve`, `assert_prompt`, `assert_*_with_settings` | the matching section header | `./test-auto-approve.sh` |
| Why a guard exists or prior regression | [Design history](architecture/design-history.md) | commits: AskUserQuestion fix, malformed-settings hardening | `AskUserQuestion` exit, `jq empty` | "Malformed settings.json: should prompt (COR-001)" (no test covers the `AskUserQuestion` exit) | `./test-auto-approve.sh` |
| Caller-granted permissions, secrets passed by name, or the reusable-workflow contract behind a caller | [PSD401 reusable workflow integration](integrations/psd401-reusable-workflows.md) | the `permissions:`, `secrets:`, and `uses:` blocks in `.github/workflows/*.yml` | job-level `permissions`, named `secrets:` (not `inherit`), `uses: PSD401/.github/...@<sha> # <version>` | none (no tests for workflow) | YAML review; compare the caller's grants with the caller inventory on the integration page |
| OpenWiki refresh, workflow triggers, or secrets passed to the caller | [Wiki maintenance](operations/wiki-maintenance.md) | `.github/workflows/openwiki-update.yml` | `paths-ignore`, concurrency `openwiki`, `secrets` block (named secrets, not `inherit`), `uses: ...reusable-openwiki.yml@498efc8d277028669f871439e34e0a1998e8e61c # v1.25.0` | none (no tests for workflow) | YAML review; manual `workflow_dispatch` on the host platform |
| Security scan triggers, permissions, or reusable-workflow pin | [Security scan workflow](operations/security-scan-workflow.md) | `.github/workflows/security-scan.yml` | `permissions: contents: read`, `uses: ...reusable-security-scan.yml@498efc8d277028669f871439e34e0a1998e8e61c # v1.25.0` | none (no tests for workflow) | YAML review; manual `workflow_dispatch` on the host platform |
| Any `uses:` pin, Dependabot Actions updates, cooldown exclusions, or `@main` regressions | [GitHub Actions pinning and Dependabot](operations/action-pinning-and-dependabot.md) | `.github/dependabot.yml` (cooldown `exclude: "PSD401/.github/*"` skips the 7-day wait for org reusables only), `uses:` lines in `.github/workflows/*.yml` | `package-ecosystem: github-actions`, `cooldown.default-days: 7`, `cooldown.exclude`, `PSD401/.github/*`, 40-character SHA pin; current pins: Claude review `599c4f15b9441b76f34bd20a8fbfc427517c3f7c # v1.28.4`, the other three callers `498efc8d277028669f871439e34e0a1998e8e61c # v1.25.0` | none (no tests for workflow) | `grep -rn '@main' .github/workflows` (should print nothing) |
| Claude review triggers, Dependabot guard, or `pull-requests` permission | [Claude review workflow](operations/claude-review-workflow.md) | `.github/workflows/claude-review.yml` | `on.pull_request.types`, `if: github.actor != 'dependabot[bot]'`, `permissions: pull-requests: write` (the caller grants `pull-requests: write`, `contents: read`, `issues: read`; no `id-token`) | none (no tests for workflow) | YAML review; open, reopen, or push to a non-Dependabot pull request and check the Actions run (no `workflow_dispatch`) |
| Dependabot auto-merge gate, merge method, or top-level permissions | [GitHub Actions pinning and Dependabot](operations/action-pinning-and-dependabot.md#dependabot-auto-merge-caller) | `.github/workflows/dependabot-auto-merge.yml` | `github.event.pull_request.user.login`, `permissions: {}`, `merge_method: squash` | none (no tests for workflow) | YAML review; `grep -rn '@main' .github/workflows` (should print nothing) |

### Validation

- Default check for any hook or harness change: `./test-auto-approve.sh`. It has no external dependencies and exits 1 when any case fails.
- Quieter variant that keeps failure details: `set -o pipefail; ./test-auto-approve.sh | grep -E 'FAIL|Results'`.
- Syntax-only check: `bash -n auto-approve-safe.sh`.
- Before trusting an approve-case failure, confirm `HOME` is set and `$HOME/.claude/settings.json` exists. Several approve cases depend on it; see [Test suite](testing/test-suite.md#environment-dependencies).

There is no build, package, or release step in this repository, so no broader validation is defined.

## Things to know before changing code

- The hook must print nothing for every non-approval path. Empty output is the prompt fallback that the tests assert.
- The hook never reads `allow` rules and never emits `deny`.
- Compound commands are matched as one string, so a deny or ask rule does not cover segments after `&&`. This is a verified gap; see [Rule matching](domain/rule-matching.md#known-gaps).
- Dependabot's cooldown exclusion is deliberate and narrow. `"PSD401/.github/*"` in `.github/dependabot.yml` lets the organization's own reusable workflows be proposed immediately, while every third-party action keeps the 7-day wait. The exclusion is a dated decision: Decided (a staff member, 2026-12-17). Changing the owner casing or adding third-party exclusions changes that policy; see [GitHub Actions pinning and Dependabot](operations/action-pinning-and-dependabot.md).
- A reusable workflow cannot widen its caller's token. Each caller grants its own job-level permissions, and the Claude review caller grants `pull-requests: write` rather than `id-token: write`. See [PSD401 reusable workflow integration](integrations/psd401-reusable-workflows.md#the-caller-grant-rule).
- Generated files live under `openwiki/`. Do not hand-edit them as a routine fix; see [Wiki maintenance](operations/wiki-maintenance.md).

## Backlog

- Reusable OpenWiki workflow internals (`PSD401/.github/.github/workflows/reusable-openwiki.yml` pinned at `498efc8d277028669f871439e34e0a1998e8e61c`, v1.25.0) are evidence-blocked: the file is not in this repository, so the wiki describes only the caller in `.github/workflows/openwiki-update.yml`.
- Reusable Claude review internals (`PSD401/.github/.github/workflows/reusable-claude-review.yml` pinned at `599c4f15b9441b76f34bd20a8fbfc427517c3f7c`, v1.28.4, including its re-review logic and whether the review is enforced as a required check) are evidence-blocked: the file is not in this repository, so the wiki describes only the caller in `.github/workflows/claude-review.yml` and the intent recorded in commits `1ef84f6` and `379536b` (not verified in this checkout).
- Reusable Dependabot auto-merge internals (`PSD401/.github/.github/workflows/reusable-dependabot-auto-merge.yml` pinned at `498efc8d277028669f871439e34e0a1998e8e61c`, v1.25.0, including the rule that classifies which updates qualify) are evidence-blocked: the file is not in this repository, so the wiki describes only the caller in `.github/workflows/dependabot-auto-merge.yml` and the scope stated in its header comment.
- Reusable security scan internals (`PSD401/.github/.github/workflows/reusable-security-scan.yml` pinned at `498efc8d277028669f871439e34e0a1998e8e61c`, v1.25.0) are evidence-blocked for the same reason; see [Security scan workflow](operations/security-scan-workflow.md).
