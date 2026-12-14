---
type: Test Suite
title: Test Suite (test-auto-approve.sh)
description: Structure of the bash harness test-auto-approve.sh for the auto-approve hook, covering its four assertion helpers, the 20-section behavior matrix keyed by section headers, the HOME and settings-file dependencies that decide which cases pass, known coverage gaps, and narrow commands for running it quietly.
tags: [testing, harness, bash, regression, validation]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-14T08:10:46.495Z
sources:
  - id: openwiki-source-4ebded89f06232d9c55cab35
    resource: repo://auto-approve-safe.sh
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-986bc1e45e74e27804a1c65e
    resource: repo://test-auto-approve.sh
generated: { by: "openwiki/0.7.2", at: "2026-12-14T08:10:46.495Z" }
---

# Test Suite

`test-auto-approve.sh` is a single bash harness with 66 cases: 65 calls to its four assertion helpers plus one inline audit-log check. It runs `auto-approve-safe.sh` as a subprocess for each case and asserts on the hook's stdout, so every check is end to end through the JSON contract described in [Hook decision flow](../architecture/hook-decision-flow.md). The harness has no access to the hook's internal functions. The count of 66 matches the "66 tests" statement in `README.md`.

## When to consult this page

Consult this page to find the existing test for a behavior before adding one, to choose a narrow validation command, or to understand why a run fails on a machine where `HOME` is unset or the Claude Code settings file is missing or lacks the expected rules.

## Harness mechanics

- `HOOK` is `$(dirname "$0")/auto-approve-safe.sh`, so the hook is resolved next to the test script.
- `TMPDIR_TEST` is created with `mktemp -d` and removed by an `EXIT` trap. Settings files and the log file used by the log case live there.
- Four helpers wrap the hook. `assert_approve` and `assert_prompt` run it with no `CLAUDE_SETTINGS` override, so the hook uses its default settings path. `assert_approve_with_settings` and `assert_prompt_with_settings` add `CLAUDE_SETTINGS=<file>`.
- "Approve" means stdout contains the token `"allow"`. "Prompt" means stdout is empty or does not contain `"allow"`. A failing assertion prints the actual stdout, and the helper increments `FAIL`.
- Neither the test script nor its helpers enable `set -e` or `set -u`. A failed assertion does not abort the run; the suite continues to the end and then exits 1 if `FAIL` is greater than zero, or 0 otherwise.
- The log case is the only check that reads a file instead of stdout. It sets `CLAUDE_PERMISSIONS_LOG` to a file under `TMPDIR_TEST`, parses it with `jq`, and compares the `tool` and `input` fields.

## Behavior matrix

The section headers are stable, searchable strings. The suite has 20 section headers, each written as `echo "--- <header> ---"`. Search `test-auto-approve.sh` for the header text, without the dashes, to jump to a case. The "Cases" column is the number of assertions under that header, counted from the source; "mixed" rows contain both allow and prompt expectations, and the expectation split is noted in parentheses.

| Behavior under test | Section header (search key) | Cases | Expected |
|---|---|---|---|
| Bash false positives (compound `&&`, command substitution) | "Bash: should approve (heuristic false positives)" | 3 | allow |
| Bash deny rules (sudo, rm -rf, git reset --hard, force push, dd, chmod, nc) | "Bash: should prompt (deny rules)" | 10 | prompt |
| Bash ask rules (git push, rm) | "Bash: should prompt (ask rules)" | 2 | prompt |
| Read secrets under deny rules | "Read: should prompt (deny rules for secrets)" | 8 | prompt |
| Edit cross-application of deny rules | "Edit: should prompt (deny rules cross-apply to Write/Edit)" | 4 | prompt |
| Write cross-application of deny rules | "Write: should prompt (deny rules cross-apply to Write/Edit)" | 3 | prompt |
| Safe Edit and Write files | "Edit/Write: should approve (safe files)" | 2 | allow |
| Safe Read files | "Read: should approve (safe files)" | 2 | allow |
| Other tools (Glob, Grep, WebSearch) | "Other tools: should approve" | 3 | allow |
| Whitespace bypass prevention | "Bash: should prompt (whitespace bypass prevention, SEC-001)" | 3 | prompt |
| Malformed or non-JSON input | "Malformed input: should prompt (TEST-001)" | 3 | prompt |
| Missing settings file | "Missing settings.json: should prompt (TEST-002)" | 1 | prompt |
| Malformed settings file | "Malformed settings.json: should prompt (COR-001)" | 2 | prompt |
| Settings with no deny or ask keys | "Valid settings with no deny/ask keys: should approve (TEST-002 edge)" | 1 | allow |
| Malformed rules skipped, valid rules still apply | "Malformed rules in settings: should still process valid rules (TEST-004)" | 3 | mixed (2 prompt, 1 allow) |
| Globstar and trailing-glob file paths | "glob_to_regex edge cases via file paths (TEST-003)" | 5 | mixed (4 prompt, 1 allow) |
| Cross-tool isolation | "Cross-tool isolation (TEST-006)" | 3 | mixed (2 allow, 1 prompt) |
| Empty Bash command, empty or missing file_path | "Empty command/file_path (TEST-009, TEST-010)" | 4 | prompt |
| Bash glob edge cases | "Bash glob edge cases (TEST-005)" | 3 | mixed (2 prompt, 1 allow) |
| Audit log content | "Log file verification (TEST-008)" | 1 | log file created with tool `Bash` and input `echo hello` |

Across the table, 16 cases expect allow, 49 expect prompt, and 1 is the log-file check, for 66 in total.

Stateful lifecycle matrix (initial state, transitions, reset, reuse): not applicable to the harness. The hook keeps no in-memory state between invocations, but each approved invocation appends a line to the audit log, which is a file-level side effect. Isolation between cases comes from per-assertion settings files, and only the log case redirects the log to `TMPDIR_TEST`; see the log side effect under Environment dependencies.

## Known coverage gaps

The following behaviors are confirmed by the current hook source and have no assertion in this suite, so a regression in them would not be detected:

- **Compound-command bypass of prefix rules.** The Bash rule loop matches the whole command string against the rule glob. `git status && sudo ls` is approved even though `Bash(sudo *)` is a deny rule. The compound `&&` cases in the suite only check that benign compounds are approved. See [Rule matching](../domain/rule-matching.md#known-gaps).
- **Non-letter tool names in rules are ignored.** The rule parser accepts only `^([A-Za-z]+)\(...\)$` or a bare `^([A-Za-z]+)$`; any other entry is skipped with `continue`. The malformed-rule case uses `"not a valid rule!!!"`, which is skipped, but no case exercises a rule tool name containing digits, underscores, or similar characters.
- **Bare `sudo` is approved under `Bash(sudo *)`.** The Bash glob requires a literal space after `sudo`, so the bare command is not matched. No case asserts this.
- **Audit log fields are only partly asserted.** The log case checks `tool` and `input` only. The `ts` and `reason` fields and the 500-character truncation of `input` are not asserted.
- **The `AskUserQuestion` early exit has no assertion.** The hook exits silently on that tool name before extracting input or reading settings (hook line 22), and no case in the suite names it. Add one next to the "Other tools" section if that guard changes.

## Environment dependencies

These are the real constraints you will hit when running the suite.

- **Required tools.** The hook parses JSON with `jq`, and the log case also calls `jq`. `README.md` lists `jq` and `bash` 4+ as requirements.
- **`HOME` drives the default paths.** When `CLAUDE_SETTINGS` is unset, the hook reads `$HOME/.claude/settings.json`; when `CLAUDE_PERMISSIONS_LOG` is unset, it writes `$HOME/.claude/permissions.log`. The hook runs with `set -euo pipefail` and `trap 'exit 0' ERR`, so with `HOME` unset it exits before printing any `allow` decision. In that state all 16 allow expectations fail: the 10 default-path approve cases and the 6 approve cases that pass explicit settings files, because those still reach the unset `$HOME` in the log path. Prompt expectations still pass, because empty stdout is a prompt. The suite does not contain a case for the unset-`HOME` path. A previous run in one environment reported 16 failures, which matches this count; the source alone does not confirm that report.
- **The ten default-path approve cases need a parseable settings file.** They are "compound && with echo", "simple allowed command", "command substitution", "Edit normal source file", "Write normal source file", "Read normal source file", "Read package.json", "Glob", "Grep", and "WebSearch". They pass only when `$HOME/.claude/settings.json` exists and parses. If the file is missing, the hook exits before printing `allow`; if the file is malformed, the hook falls back to prompt. Both cases then fail.
- **Default-path prompt cases depend on the user's rules.** Of the 37 default-path prompt cases, 32 pass only if the settings file is absent or its `deny` or `ask` entries match the input. A present file without matching rules lets the hook approve, and the prompt assertion fails. Only three malformed-input cases and two empty-Bash-command cases exit before the settings file is read, so they pass regardless. A failure list made only of prompt cases therefore points at the local settings file, while a list made only of approve cases usually points at a missing or unparseable file or an unset `HOME`.
- **Explicit-settings cases are self-contained.** The `_with_settings` cases point `CLAUDE_SETTINGS` at files written under `TMPDIR_TEST`, except the missing-file case, which points at a `/tmp/nonexistent-settings-<epoch>.json` path that is never created.
- **Approve cases write to the real audit log.** Only the log case sets `CLAUDE_PERMISSIONS_LOG`. Every other approve assertion, including the explicit-settings ones, lets the hook append to `$HOME/.claude/permissions.log` when `~/.claude` exists. The append is best-effort, so a missing directory does not fail the case. Running the suite on a developer machine therefore leaves approval entries in that log.

## Commands

- Full run: `./test-auto-approve.sh`. It prints every PASS and FAIL line and exits 1 if any assertion failed.
- Quiet run that keeps failure details: `set -o pipefail; ./test-auto-approve.sh | grep -E 'FAIL|Results'`. The filter keeps failing lines and the summary line, and `pipefail` preserves the suite's exit status through the pipeline.
- Syntax-only check of the hook before running: `bash -n auto-approve-safe.sh`.

The suite has no external services and no build step, so it is the appropriate narrow check for any change to the hook or the harness. No broader validation is defined in this repository's documentation.

## Adding a test

1. Find the section that matches the behavior in the matrix above, or add a new section with a header in the same `echo "--- ... ---"` style.
2. Use `assert_approve` or `assert_prompt` for the default settings path, or the `_with_settings` variants with a file under `TMPDIR_TEST`. Remember that default-path prompt cases depend on the local settings file, so prefer the `_with_settings` variants for new deny-rule cases.
3. Keep JSON in single quotes and escape inner quotes, as the existing cases do.
4. If the total changes, update the "66 tests" count in the README's Testing section. [Quickstart](../quickstart.md) does not state a count.

## Related pages

- [Hook decision flow](../architecture/hook-decision-flow.md) defines the outcomes the tests assert.
- [Design history](../architecture/design-history.md) records why the `AskUserQuestion` exit and the settings guards exist.
- [Installation and configuration](../operations/installation-and-configuration.md) covers the environment overrides the tests use.
- [Audit log](../domain/audit-log.md) describes the log fields that the log test checks only partially.
- [Rule matching](../domain/rule-matching.md) explains the glob and prefix semantics behind the Bash and file-path cases.
