---
type: Runtime Component
title: Hook Decision Flow
description: How auto-approve-safe.sh turns a Claude Code PermissionRequest into an allow decision or a silent fallback to the normal prompt, including every early exit, the Bash whitespace trim, and the fail-safe paths.
tags: [hook, permission-request, runtime, fail-safe]
openwiki:
  roles: [architecture, workflow]
  change_kinds: [lifecycle, tool-dispatch, fail-safe]
  source_paths: [auto-approve-safe.sh]
  symbols: [TOOL_NAME, TOOL_INPUT, BLOCKED, glob_to_regex]
  test_paths: [test-auto-approve.sh]
  invariants:
    - Any parse, settings, or runtime error must produce no stdout so Claude Code shows the normal prompt.
    - Only an explicit non-matching deny/ask evaluation produces the allow JSON.
    - AskUserQuestion is never auto-approved.
    - Bash commands are whitespace-trimmed before rule matching.
  validation_commands: ["./test-auto-approve.sh"]
verified:
  - by: openwiki/0.7.2
    at: 2026-11-30T08:10:21.655Z
sources:
  - id: openwiki-source-4ebded89f06232d9c55cab35
    resource: repo://auto-approve-safe.sh
  - id: openwiki-source-986bc1e45e74e27804a1c65e
    resource: repo://test-auto-approve.sh
generated: { by: "openwiki/0.7.2", at: "2026-11-30T08:10:21.655Z" }
---

# Hook Decision Flow

`auto-approve-safe.sh` is a single bash script that Claude Code runs for each `PermissionRequest` event. Its only decision channel is stdout. It either prints one `allow` JSON line (suppressing the prompt) or prints nothing (letting the normal prompt appear). It never prints a `deny` decision: a request the user has blocked in `settings.json` is handled by printing nothing. The only other side effect is the audit-log append described in [Audit log](../domain/audit-log.md).

## When to consult this page

Read this page before changing which tools are auto-approved, how input is extracted per tool, what happens on bad input, the order of early exits, or what the hook prints. Glob and regex semantics of individual rules live in [Rule matching](../domain/rule-matching.md); this page owns the surrounding control flow that calls that matcher.

## Input contract

The hook reads one JSON object from stdin (`INPUT=$(cat)`) and uses three fields:

- `tool_name` (required). An empty value, including unparseable input, falls back to the prompt.
- `tool_input.command` for `Bash`.
- `tool_input.file_path` for `Read`, `Write`, and `Edit`.
- `reason` (optional, copied into the audit log).

Every other tool gets an empty `TOOL_INPUT`. For such a tool, a bare-tool rule or a pattern rule naming the same tool blocks the call, because a pattern rule with no extractable input blocks conservatively (see [Block-rule evaluation](#block-rule-evaluation)). A tool that matches no rule is approved.

## Decision pipeline

The script evaluates these steps in order. Line numbers refer to `auto-approve-safe.sh`.

1. Install `set -euo pipefail` and `trap 'exit 0' ERR` (L5-L6), then resolve `SETTINGS` and `LOG_FILE` from `CLAUDE_SETTINGS` and `CLAUDE_PERMISSIONS_LOG`, falling back to `$HOME` paths (L8-L9).
2. Read stdin and parse `tool_name` and `reason` with `jq`. A parse failure is swallowed by `|| true` (L12-L16).
3. Exit silently if `TOOL_NAME` is empty (L19).
4. Exit silently if `TOOL_NAME` is `AskUserQuestion` (L22). This check runs before tool-specific extraction and before any settings are read, so the tool always falls through to the prompt. The tool is routed through `PermissionRequest` in recent Claude Code versions, and auto-approving it would swallow the user's answer (see [Design history](design-history.md)).
5. Extract the input for the tool (L25-L33):
   - `Bash`: read `tool_input.command`, then trim whitespace (details below).
   - `Read`, `Write`, `Edit`: read `tool_input.file_path`. An empty path is not an early exit here.
   - Any other tool: `TOOL_INPUT` is set to the empty string.
6. Exit silently if the tool is `Bash` and the trimmed command is empty (L36).
7. Exit silently if the settings file does not exist (L39-L41).
8. Exit silently if `jq empty` fails on the settings file (L46-L48). This runs before any rule extraction, so a malformed settings file cannot empty the rule sets and approve everything.
9. Read `.permissions.deny[]?` and `.permissions.ask[]?` (L50-L51) and join them into one list, deny first, then ask (L54). The `allow` key is never read.
10. Loop over the block-rule lines. The first rule that matches sets `BLOCKED=true` and breaks (L96-L149).
11. If `BLOCKED` is true, exit 0 with no output (L152-L154).
12. Otherwise print the allow JSON (L157), append one audit entry (L159-L169), and exit 0 (L171).

```mermaid
flowchart TD
  A["Read PermissionRequest JSON from stdin"] --> B["Parse tool_name and reason with jq"]
  B --> C{"tool_name empty?"}
  C -- yes --> P["Print nothing: normal prompt"]
  C -- no --> D{"tool_name is AskUserQuestion?"}
  D -- yes --> P
  D -- no --> E{"tool_name is Bash?"}
  E -- yes --> F["Read tool_input.command and trim whitespace"]
  F --> G{"Trimmed command empty?"}
  G -- yes --> P
  G -- no --> K{"Settings file exists?"}
  E -- no --> H{"tool_name is Read, Write, or Edit?"}
  H -- yes --> I["Read tool_input.file_path"]
  H -- no --> J["TOOL_INPUT stays empty"]
  I --> K
  J --> K
  K -- no --> P
  K -- yes --> L{"jq empty accepts settings?"}
  L -- no --> P
  L -- yes --> M["Collect permissions.deny then permissions.ask"]
  M --> N{"Any rule matches tool and input?"}
  N -- yes --> P
  N -- no --> Q["Print allow decision JSON"]
  Q --> R["Append JSONL entry to audit log"]
  R --> S["Exit 0"]
```

Caption: the hook's branching control flow. Every branch that ends in "Print nothing" leaves stdout empty, so Claude Code shows the normal permission prompt.

## Bash whitespace trimming

For `Bash`, the command is trimmed with `printf '%s' "$TOOL_INPUT" | sed 's/^[[:space:]]*//;s/[[:space:]]*$//'` (L28). The purpose, stated in the script comment, is to stop a bypass such as `" sudo rm -rf /"` from failing a `sudo *` rule.

- The trim removes leading and trailing POSIX whitespace (spaces, tabs, and other `[[:space:]]` characters). Interior whitespace is left alone.
- `sed` works line by line, so the trim applies to the start and end of every line of a multi-line command, not only to the whole string. Trailing newlines are also dropped by command substitution.
- The trimmed value is the one used for block matching (L129-L132 and L136-L147), for the empty-command exit (L36), and for the audit `input` field (L160).
- The trim is applied only to `Bash`. File paths from `Read`, `Write`, and `Edit` are not trimmed, and `reason` is not trimmed.

The harness covers leading spaces, a leading tab, and a trailing space in the section "Bash: should prompt (whitespace bypass prevention, SEC-001)" (see [Test suite](../testing/test-suite.md)).

## Block-rule evaluation

The loop at L96-L149 is the only place where a rule can block. It is summarized here; glob and regex details are in [Rule matching](../domain/rule-matching.md).

- Each line of the combined list is parsed with `^([A-Za-z]+)\((.+)\)$` (a `ToolName(pattern)` rule) or `^([A-Za-z]+)$` (a bare `ToolName` rule). Any other line, including empty lines and names with digits, underscores, or colons, is skipped with `continue`.
- A rule applies if its tool name equals `TOOL_NAME`, or if both names are in the substring test against `"Read Write Edit"` (L113-L120). That test is a substring check, not a word match, so a short fragment such as `Ed` also passes it.
- A bare rule blocks every call of that tool.
- For `Bash`, the pattern is an unquoted bash glob compared with `==` against the trimmed command.
- For other tools, an empty `TOOL_INPUT` blocks conservatively (L136-L140). Otherwise the pattern is converted with `glob_to_regex` and matched with `=~`.

Because the loop breaks on the first match, rule order does not change the outcome.

## Output contract

The only approval output is one line:

```json
{"hookSpecificOutput":{"hookEventName":"PermissionRequest","decision":{"behavior":"allow"}}}
```

No other output exists. A deny, an ask, a skipped request, or any error is expressed by printing nothing. The hook never emits a `deny` decision, so user-configured rules are enforced only by withholding approval. The exit status is always 0 on every path the script takes, but Claude Code's decision comes from stdout, not from the exit status.

## Fail-safe behavior

- `set -euo pipefail` with `trap 'exit 0' ERR` means any unhandled command failure exits 0 with no output, which is the prompt fallback. Because the trap is installed on line 6, it is active for later failures in the script.
- `set -u` makes an unset `HOME` fatal at L8 and L9, before any decision is made. Nothing is printed, so the request prompts. This path is not covered by the harness, and the harness does not unset `HOME`.
- Input parse failures are swallowed (L15-L16), and the empty `tool_name` then exits silently (L19). Malformed JSON, empty stdin, and plain text all reach this path (test sections "Malformed input" and the first assertions in that block).
- A missing settings file (L39-L41) and malformed settings JSON (L46-L48) both prompt. Test sections "Missing settings.json" and "Malformed settings.json (COR-001)" pin these outcomes.
- An individual malformed rule is skipped (L107), and valid rules still apply. Test section "Malformed rules in settings (TEST-004)" covers this.
- Logging is last. The log append is `>> "$LOG_FILE" 2>/dev/null || true` (L169), so a logging failure cannot change the decision. The allow JSON is printed before the log write (L157).

### Known gaps in the fail-safe design

- **Wrong-typed rule lists fail open.** L50-L51 use `.permissions.deny[]?` and `.permissions.ask[]?`. The `?` suppresses iteration errors, so a valid JSON file whose `deny` or `ask` value is not an array (for example, a string) produces no rules and the hook approves. The `jq empty` guard at L46 only checks JSON syntax. No harness case covers this. This is a reading of the script's jq expressions, not a run result.
- **Early exits are not logged.** A prompted request writes nothing to the audit log, so the log cannot show what was asked (see [Audit log](../domain/audit-log.md)).
- **Non-letter tool names cannot be blocked.** Rules naming tools with digits or underscores are skipped at parse time, so such deny entries never match (see [Rule matching](../domain/rule-matching.md)).

## Invariants for future changes

- A non-approval path must never print to stdout. The harness treats empty output as "prompt".
- Only the allow line may be printed. Do not add a `deny` output form.
- The `AskUserQuestion` exit must stay before tool-specific extraction and before settings are loaded.
- The `jq empty` settings check must stay before rule extraction. Removing it reintroduces the malformed-settings bypass that the COR-001 test guards.
- Bash commands must be trimmed before the empty-command check and before block matching.
- `allow` rules in `settings.json` are not read. Approval depends only on the absence of a matching deny or ask rule.
- The audit write must stay after the allow line and must not change the exit path.

## Extension points

- **New tool input extraction.** Add a branch to the `TOOL_NAME` if-chain at L25-L33 that sets `TOOL_INPUT`. Until then, a tool's pattern rules block it conservatively, and only bare-tool rules or same-name rules can match it.
- **Settings and log locations.** `CLAUDE_SETTINGS` and `CLAUDE_PERMISSIONS_LOG` override the defaults. They exist for tests and are described in [Installation and configuration](../operations/installation-and-configuration.md).
- **Rule syntax.** Changes to parsing or matching belong inside the loop at L96-L149, as described in [Rule matching](../domain/rule-matching.md).

## Focused validation

- Run `./test-auto-approve.sh` for the full harness. Section headers that say "should approve" map to allow outcomes, and headers that say "should prompt" map to silent exits.
- Several cases rely on the environment. The approve cases that do not set `CLAUDE_SETTINGS` read `$HOME/.claude/settings.json`, and so do some "should prompt" cases that check deny rules without setting `CLAUDE_SETTINGS`. Those prompt cases pass when the file is missing. See [Test suite](../testing/test-suite.md) for the full list.
- No harness case covers the `AskUserQuestion` exit, the unset-`HOME` path, or a wrong-typed `deny`/`ask` value.
- For a single case, pipe JSON into the script with `CLAUDE_SETTINGS` and `CLAUDE_PERMISSIONS_LOG` pointing at temp files, then check stdout for the allow line or for empty output.

## Related pages

- [Architecture overview](overview.md) places this hook in the Claude Code permission flow.
- [Rule matching](../domain/rule-matching.md) owns the block-rule grammar, matchers, and known matcher gaps.
- [Audit log](../domain/audit-log.md) owns the entry written after an allow.
- [Test suite](../testing/test-suite.md) maps behaviors to test sections and lists environment dependencies.
- [Design history](design-history.md) records why the AskUserQuestion exit and the settings guard exist.
