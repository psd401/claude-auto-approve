---
type: Data Artifact
title: Audit Log
description: Format, write semantics, timestamp and truncation rules, best-effort failure behavior, and retention recipe of the JSONL permissions.log that records every auto-approval made by the PermissionRequest hook.
tags: [audit-log, jsonl, logging, permissions]
openwiki:
  roles: [domain, operations]
  change_kinds: [log-format, persistence]
  source_paths: [auto-approve-safe.sh]
  symbols: [LOG_FILE, TRUNCATED_INPUT, TS]
  test_paths: [test-auto-approve.sh]
  invariants:
    - Only approvals are logged; prompted requests produce no log line.
    - Each log line is one JSON object with keys ts, tool, input, reason, decision.
    - Logging failures never change the approval decision.
    - The input field is truncated to 500 characters.
  validation_commands: ["./test-auto-approve.sh"]
verified:
  - by: openwiki/0.7.2
    at: 2026-11-30T08:10:21.655Z
sources:
  - id: openwiki-source-4ebded89f06232d9c55cab35
    resource: repo://auto-approve-safe.sh
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-986bc1e45e74e27804a1c65e
    resource: repo://test-auto-approve.sh
generated: { by: "openwiki/0.7.2", at: "2026-11-30T08:10:21.655Z" }
---

# Audit Log

Every time the hook approves a request, it appends one JSON object to a JSONL file. The log is the only persistent record of what was auto-approved, and the README recommends reviewing it periodically to tune allow and deny rules. The writer is the final step of the [Hook decision flow](../architecture/hook-decision-flow.md).

The log is best-effort. Only approvals are recorded, and write errors are suppressed, so a missing line does not prove that a request was prompted rather than approved.

## When to consult this page

Consult this page when changing the log schema, when debugging why a command was approved, or when writing retention tooling. Installation steps, including the environment override, are in [Installation and configuration](../operations/installation-and-configuration.md).

## Location

- Default: `$HOME/.claude/permissions.log`, resolved in `LOG_FILE` from `CLAUDE_PERMISSIONS_LOG` with that default.
- Override: `CLAUDE_PERMISSIONS_LOG`. The test suite uses it to write into a temp file.

## What gets logged

Only approvals are logged. The hook writes a log line only on the path that prints the `allow` decision. Requests that are prompted produce no log line, including:

- `AskUserQuestion`, which is never auto-approved.
- Bash commands that are empty or missing a `command` key.
- Requests whose settings file is missing or is not valid JSON.
- Requests that match a `deny` or `ask` rule.
- Requests whose input cannot be parsed.

The log therefore shows only auto-approvals. It cannot show what the user was asked about.

## Entry schema

```json
{"ts":"2026-03-20T17:23:25","tool":"Bash","input":"echo \"test\" && git status","reason":"compound command","decision":"allow"}
```

| Key | Source |
|---|---|
| `ts` | `date -u +%Y-%m-%dT%H:%M:%S`: UTC, whole seconds, no fractional part and no zone suffix |
| `tool` | `tool_name` from the hook input |
| `input` | The Bash command after whitespace trimming, or the `file_path` for Read, Write, or Edit; empty for other tools |
| `reason` | Top-level `reason` from the hook input, or empty. It is not truncated. |
| `decision` | Always `"allow"`; no other decision value is ever written |

The object is built with `jq -n -c` and `--arg` for each value. Quotes, backslashes, and other special characters in commands or paths are JSON-escaped, so each entry stays on one line.

## Write semantics

```mermaid
flowchart TD
    A[Hook reads stdin and applies rules] --> B{Blocked by deny or ask rule?}
    B -- yes --> C[Exit silently: no output, no log line]
    B -- no --> D[Print allow JSON to stdout]
    D --> E[Truncate input to 500 characters]
    E --> F[Build entry with jq -n -c and --arg]
    F --> G{Append to LOG_FILE}
    G -- succeeds --> H[Exit 0 with one new line]
    G -- fails --> I[Error suppressed, exit 0, decision unchanged]
```

- The entry is written after the allow JSON is printed, so logging never delays the decision on stdout.
- The append is `>> "$LOG_FILE" 2>/dev/null || true`. A missing directory, a permissions problem, or a `jq` failure in the log step is suppressed and cannot change the decision or the exit status. Because the redirection is processed before `2>/dev/null` takes effect, a shell message about the failed open may still reach the hook's stderr; stdout is unaffected.
- The write is not retried and is not reported anywhere else. An approval whose append failed leaves no trace.
- The code comment calls the append "atomic", but the script adds no locking. Concurrent hook runs append independently.
- Input is truncated with `${TOOL_INPUT:0:500}` before it is encoded, so the `input` value is at most 500 characters. The truncation is applied after the Bash whitespace trimming.
- `ts` is generated only at the log step, so it reflects when the approval was logged, which is effectively the decision time.

Dependency failures are different from logging failures. If `jq` is missing, the hook cannot read the tool name and exits before reaching the log step, so no approval is made and nothing is logged. The top-level `trap 'exit 0' ERR` also ends the hook with exit 0 on unexpected errors.

## Retention

The hook never rotates or truncates the file, and it does not limit its size. Retention is an operator task. The README's optional `SessionStart` snippet implements a seven-day prune:

1. If the log exists, it computes a cutoff date string `%Y-%m-%d` seven days back. It tries the BSD `date -v-7d` form and then the GNU `date -d '7 days ago'` form, and skips pruning if neither works.
2. It writes `jq -c "select(.ts >= \"$CUTOFF\")"` output to a temporary file and moves that file over the log. Failures are ignored, and a failed `mv` removes the temporary file.

Because `ts` is a lexicographically sortable ISO-like string, the `>=` string comparison against a date-only cutoff keeps entries from the cutoff day onward. The cutoff is computed in local time while `ts` is UTC, so the boundary can differ by a day from the local calendar. Changing the timestamp format would break this comparison. The snippet also replaces the file without locking, so an approval appended during the prune can be lost.

## Invariants for future changes

- Keep one JSON object per line. The test "log file created with valid JSON and correct fields" parses the file with `jq`.
- Keep the key names stable. The retention snippet depends on `ts`, and the README's log example documents the rest.
- Keep the `ts` format sortable, or update the README retention snippet in the same change.
- Keep logging after the allow output and keep its errors suppressed, so logging cannot change the decision.
- Keep logging limited to the allow path unless the README and this page are updated to describe the new record types.

## Focused tests

- The "Log file verification (TEST-008)" section of `test-auto-approve.sh` runs one approval with `CLAUDE_PERMISSIONS_LOG` pointed at a temp file. It checks that the file parses as JSON and that `tool` is `Bash` and `input` is `echo hello`.
- It does not check `ts`, `reason`, `decision`, the absence of lines for prompted requests, failure suppression, or the 500-character limit. Add focused checks there if those rules change.

## Related pages

- [Hook decision flow](../architecture/hook-decision-flow.md) owns the point at which the entry is written.
- [Installation and configuration](../operations/installation-and-configuration.md) covers the environment override and installing the optional rotation snippet.
- [Test suite](../testing/test-suite.md) describes the log-verification test.
