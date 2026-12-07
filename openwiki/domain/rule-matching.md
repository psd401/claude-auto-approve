---
type: Domain Rule
title: Deny and Ask Rule Matching
description: Semantics of deny and ask rules read from Claude Code settings.json, including Bash glob matching, file-path globstar regexes, Read/Write/Edit cross-application, bare-tool rules, and verified gaps such as compound commands and non-letter tool names.
tags: [rules, deny, ask, glob, matching, settings]
openwiki:
  roles: [domain, architecture]
  change_kinds: [rule-matching, glob, cross-tool]
  source_paths: [auto-approve-safe.sh]
  symbols: [glob_to_regex, FILE_PATH_TOOLS, ALL_BLOCK_RULES, BLOCKED]
  test_paths: [test-auto-approve.sh]
  invariants:
    - Rules are read only from permissions.deny and permissions.ask; permissions.allow is never consulted.
    - Bash rule patterns are matched as whole-string bash globs against the trimmed command.
    - Read, Write, and Edit share rules in both directions; no other tool pairs share rules.
    - A bare tool-name rule blocks every call of that tool.
    - A pattern rule for a tool with no extractable input blocks conservatively.
  validation_commands: ["./test-auto-approve.sh"]
verified:
  - by: openwiki/0.7.2
    at: 2026-12-07T08:09:32.564Z
sources:
  - id: openwiki-source-4ebded89f06232d9c55cab35
    resource: repo://auto-approve-safe.sh
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-986bc1e45e74e27804a1c65e
    resource: repo://test-auto-approve.sh
generated: { by: "openwiki/0.7.2", at: "2026-12-07T08:09:32.564Z" }
---

# Deny and Ask Rule Matching

The hook has no rules of its own. It treats the user's `permissions.deny` and `permissions.ask` entries in `settings.json` as the single source of truth and withholds auto-approval when any entry matches. A matched rule never produces a `deny` decision; the hook simply emits nothing, so Claude Code shows the normal prompt. This page explains how entries are parsed and matched. The control flow that calls this logic is in [Hook decision flow](../architecture/hook-decision-flow.md).

## When to consult this page

Consult this page when a command or path is unexpectedly approved or unexpectedly prompted, when adding support for new rule syntax, or when changing glob semantics. Check the [known gaps](#known-gaps) before assuming the matcher is complete.

## Rule grammar

The rule lists are read with `jq -r` from `permissions.deny` and `permissions.ask` and joined into one newline-separated list. Each line is then parsed with two regexes in order:

- `ToolName(pattern)` where the tool name is letters only (`^([A-Za-z]+)\((.+)\)$`).
- A bare `ToolName` (letters only), which matches every call to that tool.

Any other entry is skipped silently. This includes names with digits, underscores, or colons, so MCP-style names such as `mcp__srv__danger` never match even when listed under `deny`. Entries are not trimmed before parsing, so an entry with leading whitespace fails both anchored regexes and is skipped.

## Tool pairing

A rule is considered for a request only when its tool name equals the request's tool name, or when both names appear inside the string `Read Write Edit`:

- Same tool: always compared.
- `Read`, `Write`, `Edit` rules apply to each other, so `Read(**/.env*)` also blocks `Edit` and `Write` on the same paths. The test section "Cross-tool isolation (TEST-006)" covers this.
- Other tools are isolated; a `Bash(...)` rule never blocks `Read`, and a `Read(...)` rule never blocks `Bash`.

The group test is a substring check (`"$FILE_PATH_TOOLS" == *"$RULE_TOOL"*`), not a list-membership check. A rule name that is only a fragment of `Read Write Edit`, such as `Ed`, therefore also cross-applies to `Edit`. No test covers this, and it is low risk because real Claude Code tool names are full words.

## Matching engines

The per-rule decision follows the order below. Bare-tool rules return before any engine runs.

```mermaid
flowchart TD
    A["Next non-empty rule line"] --> B{"Rule parses as Tool or Tool pattern"}
    B -- no --> A
    B -- yes --> C{"Same tool, or both in Read Write Edit"}
    C -- no --> A
    C -- yes --> D{"Pattern empty (bare tool)"}
    D -- yes --> X["BLOCKED = true, stop"]
    D -- no --> E{"Request is Bash"}
    E -- yes --> F{"Trimmed command matches bash glob"}
    F -- yes --> X
    F -- no --> A
    E -- no --> G{"Extracted input is empty"}
    G -- yes --> X
    G -- no --> H{"Path matches glob_to_regex"}
    H -- yes --> X
    H -- no --> A
```

Bash and file-path tools use different engines:

- Bash: `[[ "$TOOL_INPUT" == $RULE_PATTERN ]]` with an unquoted right-hand side, so the pattern is a bash glob matched against the whole trimmed command. `*` matches any characters including `/` and spaces. The trim is a `sed` pass that strips leading and trailing `[[:space:]]` characters, which includes tabs. It runs only for Bash. `sed` works line by line, and every test command is single-line, so multi-line commands are not covered by the tests.
- File-path tools (Read, Write, Edit): `glob_to_regex` converts the pattern to an ERE and matches with `=~`. The input is the raw `file_path`; no trimming is applied. The conversion uses placeholders so later sed passes do not rewrite earlier output:
  1. a trailing `**` becomes `.*`;
  2. `**/` becomes `(^|.*/)`, which matches any directory prefix including none;
  3. any remaining `**` becomes `.*`;
  4. `*` becomes `[^/]*`, which matches within one path segment;
  5. dots are escaped as `\.`;
  6. `$` is appended, so the regex is end-anchored.

  Only dots are escaped. Other ERE metacharacters in a pattern, such as `+`, `?`, `(`, or `[`, keep their regex meaning. The regex is not start-anchored unless the pattern begins with `**/` (which supplies the `^` alternative), so `Read(.env*)` also matches a path whose final segment merely ends in `.env`.

A file-path rule whose extracted input is empty blocks conservatively. This is the `elif [[ -z "$TOOL_INPUT" ]]` branch. Because only Bash is rejected early for empty input, the branch also applies to `Read`, `Write`, or `Edit` with an empty or missing `file_path`, and to tools such as `Glob` or `WebSearch` when they have a pattern rule.

## Bare-tool rules

A bare entry like `"Bash"` or `"Read"` sets `BLOCKED` for every call of that tool, regardless of input. Within the Read/Write/Edit group this also covers the cross-matched tools. The bare check runs before any engine, so the input is never examined.

## Known gaps

These were traced through `auto-approve-safe.sh` and checked against the rule-fixture sections of `test-auto-approve.sh`. None of these cases is exercised by a test. The README describes the deny gate as authoritative ("The hook never overrides these"), so treat them as product risks:

- **Compound commands bypass prefix rules.** A Bash rule matches the whole command string from the start. `git status && git push origin main` is auto-approved despite `Bash(git push*)` in `ask`, and `git status && sudo ls` is auto-approved despite `Bash(sudo *)` in `deny`. A prefix pattern blocks only when the whole command begins with it, so a denied segment that is not first goes undetected. The test "rm without args" (`echo rm -rf is dangerous` under `Bash(rm -rf *)`) expects approval, so the prefix-only semantics are encoded in the suite; they are not an incidental side effect the suite would catch.
- **Non-letter tool names are ignored.** A deny entry for `mcp__srv__danger` never matches, so calls to that tool are auto-approved.
- **Bare `sudo` is not covered by `Bash(sudo *)`.** The glob requires a following space, so `sudo` alone is approved.
- **Suffix matches are broad but not unbounded.** `Read(.env*)` blocks `/home/u/foo.env` and `/home/u/project/.env.local`, which is intended for secrets, but it can also block unrelated files whose final segment ends in `.env`.
- **Fragment tool names cross-match.** As described under [Tool pairing](#tool-pairing), a rule name that is a substring of `Read Write Edit` also applies to those tools. Low risk, untested.

When fixing a gap, change matching only inside the rule loop and add a focused case to the test section named in [Test suite](../testing/test-suite.md). Keep the current matcher for file paths unless the whole regex builder is being reworked, since `glob_to_regex` has its own edge-case section.

## Invariants

- The loop breaks on the first match, so rule order does not change the decision; every rule outcome is "blocked or not".
- Whitespace trimming happens before Bash matching, so leading or trailing spaces, or tabs, cannot evade a Bash rule (test section "Bash: should prompt (whitespace bypass prevention, SEC-001)"). File paths are not trimmed.
- A non-matching request is approved only after every rule is evaluated and none matched.

## Focused tests

| Behavior | Test section header in `test-auto-approve.sh` |
|---|---|
| Bash deny and ask patterns | "Bash: should prompt (deny rules)", "Bash: should prompt (ask rules)" |
| Bash glob edge cases | "Bash glob edge cases (TEST-005)" |
| Bash whitespace trimming | "Bash: should prompt (whitespace bypass prevention, SEC-001)" |
| Read/Write/Edit cross-application | "Edit: should prompt (deny rules cross-apply to Write/Edit)", "Write: should prompt (deny rules cross-apply to Write/Edit)", "Cross-tool isolation (TEST-006)" |
| glob_to_regex nested paths and trailing globstar | "glob_to_regex edge cases via file paths (TEST-003)" |
| Malformed rules skipped | "Malformed rules in settings: should still process valid rules (TEST-004)" |

Only the sections that write their own settings file exercise the matcher with known rules: TEST-003, TEST-004, TEST-005, and TEST-006. The earlier sections call the hook without `CLAUDE_SETTINGS`, so they read the developer's `~/.claude/settings.json`. A `should prompt` assertion passes when the output is empty, so those checks pass vacuously when that file is missing or lacks the matching rule. When changing matching, rely on the fixture sections.

Run `./test-auto-approve.sh` to execute these; see [Test suite](../testing/test-suite.md) for how to scope output.

## Related pages

- [Hook decision flow](../architecture/hook-decision-flow.md) calls this matching loop and owns the surrounding fallbacks.
- [Installation and configuration](../operations/installation-and-configuration.md) describes where `settings.json` comes from and how users write these rules.
- [Design history](../architecture/design-history.md) explains the whitespace and cross-tool decisions.
