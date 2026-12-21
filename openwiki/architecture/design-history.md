---
type: Design History
title: Design History and Rationale
description: Why the hook is a deny-gate and why each current guard exists, with the code comments, tests, and workflow comments that support each rationale; commit-level history is marked where it cannot be verified from this checkout.
tags: [design, history, rationale, security]
openwiki:
  roles: [architecture, repository]
  change_kinds: [design-rationale, regression-history]
  source_paths: [auto-approve-safe.sh, test-auto-approve.sh, README.md, .github/workflows/openwiki-update.yml, .github/workflows/claude-review.yml, .github/dependabot.yml]
  symbols: [AskUserQuestion guard, jq empty settings validation, TOOL_INPUT whitespace trim]
  test_paths: [test-auto-approve.sh]
  invariants:
    - The hook falls back to prompting whenever it cannot prove a request is safe to approve.
    - Settings parse failures must never empty the rule sets.
  validation_commands: ["./test-auto-approve.sh"]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-21T08:08:30.348Z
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
generated: { by: "openwiki/0.7.2", at: "2026-12-21T08:08:30.348Z" }
---

# Design History and Rationale

This page explains why the code looks the way it does. Each guard in [Hook decision flow](hook-decision-flow.md) is described below with the evidence that supports its rationale. That evidence is one of three kinds:

- **Code and test evidence**: comments in `auto-approve-safe.sh` and its workflow files, and the test sections in `test-auto-approve.sh`. These are verified against the current tree.
- **Commit-history evidence**: commit hashes, dates, authors, and commit messages cited by earlier revisions of this page. **These cannot be verified in this checkout.** The repository's reflog (`.git/logs/HEAD`) contains a single checkout entry, and commit objects are not readable here. Such statements are marked *(unverified in this checkout)*.
- **Open questions**: behavior the code shows but no recorded rationale explains.

## Why a deny-gate

The README gives the problem statement. Claude Code's built-in heuristics produce false positives on compound commands, command substitution, quoted flag names, and cross-directory reads. Subagents then wait on prompts that the parent agent cannot answer, and enterprise policy forbids `dangerouslySkipPermissions`, so there is no simple workaround. ([README.md](../../README.md), lines 5-13)

The chosen design inverts the default. The hook approves every request except those matching the user's own `deny` and `ask` rules, so `settings.json` is the single source of truth. ([README.md](../../README.md), lines 15-17) The hook never emits a `deny` decision of its own. A block is expressed by printing nothing, which leaves the normal prompt in place. This is why [Rule matching](../domain/rule-matching.md) is the core of the product.

## Current guards and their evidence

| Guard | Where | Rationale recorded in the tree | Test coverage |
|---|---|---|---|
| `AskUserQuestion` early exit | `auto-approve-safe.sh` lines 21-22 | Comment: "Never auto-approve tools that require user interaction." | **None.** No test in `test-auto-approve.sh` names or invokes `AskUserQuestion`. |
| `jq empty` settings validation | Lines 43-48 | Comment: a parse failure would otherwise approve everything "with empty rule sets." | Section "Malformed settings.json", lines 240-251 |
| Bash whitespace trim | Lines 25-28 | Comment: prevents bypass via `" sudo rm -rf /"`. | Section "whitespace bypass prevention, SEC-001", lines 209-218 |
| Pattern rule with no extractable input blocks | Lines 136-140 | Comment: "Conservatively block to avoid silently bypassing deny rules." | No test isolates this branch (see the test-isolation note below). |
| Empty Bash command prompts | Lines 35-36 | Inline comment: "Bash with no command is invalid." | Section "Empty command/file_path", lines 332-338 |
| Malformed rules are skipped | Lines 100-108 | No comment. The `continue` for unparseable rules keeps other rules active. | Section "Malformed rules in settings", lines 263-281 |
| Read/Write/Edit cross-application | Lines 111-120 | Comment: a `Read(**/.env*)` deny also blocks `Write` and `Edit` on the same paths. | Section "Cross-tool isolation", lines 312-329 |
| Silent fallback on any error | Lines 5-6 | `set -euo pipefail` with `trap 'exit 0' ERR`. | Indirect: parse and missing-file tests (lines 223-237) |

### AskUserQuestion early exit

The code comment states the intent ("Never auto-approve tools that require user interaction"), and the exit runs before tool-input extraction and before settings are read. The history behind the guard, that a later Claude Code update routed `AskUserQuestion` through `PermissionRequest` and that the hook's approval then swallowed the user's answers, is recorded in earlier revisions of this page and in [Hook decision flow](hook-decision-flow.md). *(Unverified in this checkout.)*

**No test covers this exit.** Removing the line would not fail the harness. Any change here should add a case that feeds `{"tool_name":"AskUserQuestion",...}` and expects no output.

Because the exit is unconditional, it applies even when the user has no deny entries. It is a hard-coded exception, not a settings rule.

### Settings validation before rule extraction

If `settings.json` is malformed, `jq` would fail while reading `.permissions.deny[]` and `.permissions.ask[]`. Those reads are wrapped in `|| true`, so the failure would leave both rule sets empty and approve every request. The `jq empty` check at lines 43-48 exits to prompt first. The harness pins this with "malformed settings falls back to prompt" and "malformed settings blocks sudo". ([test-auto-approve.sh](../../test-auto-approve.sh), lines 245-251)

The P0 framing and the commit that introduced the check, `c2017ff`, are recorded in earlier revisions of this page and in [Hook decision flow](hook-decision-flow.md). *(Unverified in this checkout.)*

### Whitespace trim for Bash

Lines 25-28 strip leading and trailing whitespace from Bash commands before matching. Without it, `" sudo ls /root"` does not match the `Bash(sudo *)` glob, since bash `==` matching is anchored. The harness labels these cases SEC-001. The label is a test-section identifier; no finding record is in the repository.

### Conservative block for unextractable input

For a non-Bash tool with a pattern rule (for example `Read(**/.env*)`) and no extractable input, the hook blocks instead of approving. Lines 136-140 contain the comment explaining that this avoids silently bypassing deny rules.

No test isolates this branch. The tests named "Read with empty file_path" and "Edit with missing file_path key" (lines 340-344) do not set `CLAUDE_SETTINGS`, so they read the local `~/.claude/settings.json`. They pass when that file is absent, and they pass when it contains a Read/Write/Edit pattern rule. They would fail on a machine whose settings file has only Bash rules, because the hook would approve.

### Empty Bash commands

Lines 35-36 exit to prompt for an empty Bash command, including a missing `command` key. The tests at lines 334-338 cover this case and need no settings file, because the exit happens before rule loading.

### Malformed rules are skipped

Each rule must match `ToolName(pattern)` or a bare `ToolName`. Any other rule hits `continue` (line 107), so one malformed entry does not disable the valid rules after it. The section at lines 263-281 covers this with `"not a valid rule!!!"` between two valid deny rules.

The same parser has a side effect: a rule whose tool name contains a digit, underscore, or colon never matches the `[A-Za-z]+` pattern, so it is silently ignored rather than reported. The rule-matching gap is described in [Rule matching](../domain/rule-matching.md#known-gaps).

### Read/Write/Edit cross-application

Lines 111-120 treat the three file-path tools as interchangeable for deny and ask rules. The comment gives the example: a `Read(**/.env*)` rule also blocks `Edit` and `Write`. The isolated test at lines 327-329 ("Read rule does cross-apply to Edit") covers this without relying on the local settings file.

The check is substring-based. `FILE_PATH_TOOLS` is the string `"Read Write Edit"` and the test is `*"$RULE_TOOL"*`, so a short rule tool name that happens to be a substring of that string (for example `it`) also qualifies for cross-application. No test covers this. Rule tool names in real settings are whole tool names, so the effect is unlikely, but the check is not exact.

### Environment overrides

`CLAUDE_SETTINGS` and `CLAUDE_PERMISSIONS_LOG` (lines 8-9) let the harness point the hook at temporary files. The malformed-settings, empty-rules, glob, cross-tool, and log tests all use them. The tests that do not set `CLAUDE_SETTINGS` (for example the "Edit .env" and "Read .pem" cases at lines 127-176) read the real settings file, so their outcome depends on the machine that runs them.

### Audit log written after allow

The allow JSON is printed (line 157) before the log append (lines 159-169). The append ends in `|| true`, so a logging failure never changes the decision. The log test at lines 367-389 checks the JSON fields. See [Audit log](../domain/audit-log.md).

## Timeline of decisions

Entries marked *(unverified in this checkout)* come from earlier revisions of this page. The repository state they describe is checked where possible.

**Initial release.** The hook, README, and a harness were introduced together, and the deny-gate, audit log, and Read/Write/Edit cross-application were present from the start. *(Unverified in this checkout; the reflog has no earlier history.)*

**AskUserQuestion guard.** The exit described above. The routing change in Claude Code that motivated it is *(unverified in this checkout)*. The current code has no rule for the tool, only the unconditional exit.

**Malformed-settings and bypass hardening.** The `jq empty` check, the whitespace trim, the conservative block for unextractable input, the empty-command exit, and the environment overrides are all present in the current tree with comments or tests, as described above. The commit `c2017ff` that introduced the malformed-settings fix is *(unverified in this checkout)*. The harness count rose from 37 to 66 in the same release *(unverified in this checkout)*. The current harness has 66 test invocations, matching the README at line 97, and the count includes the single log-file check at the end of the file.

**OpenWiki workflow.** `.github/workflows/openwiki-update.yml` is a thin caller of an organization-owned reusable workflow. It runs on pushes to `main` that do not touch `openwiki/**`, on a weekly cron (`0 8 * * 1`), and on manual dispatch. A concurrency group named `openwiki` with `cancel-in-progress: true` is set. The comment gives the reason: several merges in a row would otherwise queue a full wiki regeneration each, and only the last output survives. ([openwiki-update.yml](../../.github/workflows/openwiki-update.yml), lines 2-15) See [Wiki maintenance](../operations/wiki-maintenance.md).

**Claude review workflow.** `.github/workflows/claude-review.yml` runs on pull request `opened`, `synchronize`, `ready_for_review`, and `reopened`. The `synchronize` trigger lets the review re-run on each push. The file comment explains why Dependabot-triggered runs are skipped: they cannot grant `id-token: write` to the reusable workflow and fail with `startup_failure`. ([claude-review.yml](../../.github/workflows/claude-review.yml), lines 2-14) The commit that added the workflow, `1ef84f6`, and the commit that added `synchronize`, `379536b`, are *(unverified in this checkout)*. The advisory-only framing from the commit message is also unverified here. See [Claude review workflow](../operations/claude-review-workflow.md).

**Secret scoping.** The current callers pass only the secrets their reusable workflows read. `claude-review.yml` passes `BEDROCK_API_KEY` (lines 16-17). `openwiki-update.yml` passes `BEDROCK_API_KEY` and `PSD_AUTOMATION_APP_PRIVATE_KEY` (lines 25-27). `security-scan.yml` and `dependabot-auto-merge.yml` declare no `secrets:` block. The earlier use of `secrets: inherit`, and the commits `4563a70` and `e0ddb17` that narrowed it, are *(unverified in this checkout)*.

**Action pinning.** Every `uses:` reference is pinned to a full commit SHA with a same-line version comment. The current pins are:

- `claude-review.yml`, `openwiki-update.yml`, and `security-scan.yml` point at `PSD401/.github` workflows pinned to `406c3d2a3881c95086e2b92981b95992e78344d8` (`# v1.21.0`).
- `dependabot-auto-merge.yml` points at `fee7c33b6f3f1d4cb522d9a1241862da643d3874` (`# v1.23.0`).

`.github/dependabot.yml` checks `github-actions` weekly, with a 7-day cooldown before proposing an update. The earlier move from `@main` to SHA pins, commit `17c715e`, and the reason it gives (a `@main` reference runs any merge to the organization's reusable workflows immediately, with this repository's permissions and secrets) are *(unverified in this checkout)*.

**Cooldown exclusion for `PSD401/.github` reusables.** The cooldown block sets `default-days: 7` and then lists `"PSD401/.github/*"` under `exclude` (lines 8-14). Dependabot proposes updates for the organization's own reusable workflows without waiting out the seven days; every other action keeps the cooldown. The comment in the file gives the reason: the organization's reusables skip the cooldown under `standards/04` rule 4 of the psd-dev-standards set, which attributes the decision to Kris, dated 2026-12-17. That standard is not in this checkout, so the rule text and the decision date are *(unverified in this checkout)*. The file comment also explains the pattern. Dependabot names each such dependency `PSD401/.github/.github/workflows/<file>.yml` and matches the pattern case-sensitively, so the entry uses the same owner casing as the `uses:` lines. The commit that introduced the exclusion is not recorded in this checkout.

The exclusion has a practical effect on the auto-merge rule below. A patch or minor bump of a `PSD401/.github` reusable is proposed as soon as it is released, and [dependabot-auto-merge.yml](../../.github/workflows/dependabot-auto-merge.yml) can merge it once required checks pass. The seven-day wait does not apply to those bumps. This is an inference from the two files, and no test or workflow in the checkout exercises it.

**Dependabot auto-merge.** `.github/workflows/dependabot-auto-merge.yml` turns on auto-merge with squash for Dependabot pull requests that contain only patch updates to development dependencies, or patch or minor bumps of the shared `PSD401/.github` workflows. Every other Dependabot pull request waits for a person. The file comment states this rule and cites the organization standard for security pinning. ([dependabot-auto-merge.yml](../../.github/workflows/dependabot-auto-merge.yml), lines 1-18)

The pin history runs in one direction. The v1.0.0 pin at commit `1aa5f53` was replaced by `406c3d2a3881c95086e2b92981b95992e78344d8` (`# v1.21.0`) for the three reusable callers (`claude-review.yml`, `openwiki-update.yml`, and `security-scan.yml`), and by `fee7c33b6f3f1d4cb522d9a1241862da643d3874` (`# v1.23.0`) for the auto-merge caller. None of the four workflow files contains `1aa5f53`. The operations pages that describe these callers, including [GitHub Actions pinning and Dependabot](../operations/action-pinning-and-dependabot.md), list the current pins. The commit that made the replacement is not recorded in this checkout.

## Patterns to preserve

- Fail closed means fail to prompt. Every fallback path exits 0 with no output, including the path where the `ERR` trap fires. The only approval output is the single allow line on stdout.
- Guards belong before rule loading when they are unconditional (the `AskUserQuestion` exit) and after validation when they depend on settings (the `jq empty` check).
- New deny semantics belong in the rule loop with a matching test. Malformed entries are skipped with `continue`, so one bad entry does not disable other rules.
- Dependabot-triggered Claude review runs are excluded by the caller's `if:` guard. The file comment says the reusable workflow also self-guards and that both guards are needed ([claude-review.yml](../../.github/workflows/claude-review.yml), lines 11-14).

## Open questions and gaps

- **Compound commands are matched as whole strings.** Bash matching uses a glob on the full command (line 132). A deny or ask pattern does not see a later segment after `&&`, so `echo hi && sudo rm` is not caught by `Bash(sudo *)`. See the gaps in [Rule matching](../domain/rule-matching.md#known-gaps).
- **Rules with tool names containing digits, underscores, or colons are ignored.** The parser accepts only `[A-Za-z]+` (lines 100-108), so such rules are skipped with no warning.
- **Substring-based cross-application** (described above) is not covered by any test.
- **Test isolation.** Several "should prompt" and "should approve" cases in the harness do not set `CLAUDE_SETTINGS` and so read the local settings file. Their results depend on the machine. Adding `CLAUDE_SETTINGS` to those cases would remove the dependency. See [Test suite](../testing/test-suite.md).

## Related pages

- [Architecture overview](overview.md) gives the system-level view.
- [Hook decision flow](hook-decision-flow.md) describes the control flow these guards sit in.
- [Rule matching](../domain/rule-matching.md) owns rule semantics and the known gaps.
- [Test suite](../testing/test-suite.md) maps behaviors to harness sections.
- [Claude review workflow](../operations/claude-review-workflow.md), [Wiki maintenance](../operations/wiki-maintenance.md), and [GitHub Actions pinning and Dependabot](../operations/action-pinning-and-dependabot.md) cover the CI decisions summarized in the timeline.
