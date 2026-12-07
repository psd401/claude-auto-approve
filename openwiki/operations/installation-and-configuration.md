---
type: Operations Guide
title: Installation and Configuration
description: How to install the PermissionRequest hook into Claude Code, register it in settings.json, enable cross-directory reads, configure optional log retention, and which environment variables and requirements the hook depends on, including misconfiguration fallbacks.
tags: [installation, configuration, settings, claude-code, environment]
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

# Installation and Configuration

This repository ships a single hook script and no package manager artifacts. Installing means copying the script into `~/.claude/hooks/`, registering it as a `PermissionRequest` command hook, and writing deny and ask rules into `settings.json`. The rules themselves are documented in [Deny and ask rule matching](../domain/rule-matching.md).

## When to consult this page

Use this page when a user cannot get auto-approval working, when changing the README installation steps, or when a change adds a new environment variable or requirement. Check that the hook is installed and registered before debugging its logic.

## Setup steps

1. Copy `auto-approve-safe.sh` to `~/.claude/hooks/auto-approve-safe.sh` and make it executable. The README's commands do not create the `~/.claude/hooks/` directory, so create it first if it is missing.
2. Add a `PermissionRequest` entry under the `hooks` object in `~/.claude/settings.json`, pointing its `command` at the script with `timeout` 5. The README's example is:

```json
"PermissionRequest": [
  {
    "hooks": [
      {
        "type": "command",
        "command": "~/.claude/hooks/auto-approve-safe.sh",
        "timeout": 5
      }
    ]
  }
]
```

   The event name must be exactly `PermissionRequest`. The hook emits its allow decision under that same event name, so registration under another event name means the hook never produces a decision.
3. Optional: add `additionalDirectories` under `permissions` so subagents can read other project directories. This is a Claude Code setting. The hook does not read it, and it does not read `permissions.allow` either.
4. Put deny and ask entries under `permissions` in the same `settings.json`. The hook reads the `deny` and `ask` arrays at every invocation, so edits take effect on the next permission request without reinstalling.
5. Optional: add a `SessionStart` hook that prunes the audit log (see [Log retention](#log-retention-optional) below).

## Runtime environment

| Setting | Default | Purpose |
|---|---|---|
| `CLAUDE_SETTINGS` | `$HOME/.claude/settings.json` | Settings file to read deny and ask rules from |
| `CLAUDE_PERMISSIONS_LOG` | `$HOME/.claude/permissions.log` | Audit log destination (see [Audit log](../domain/audit-log.md)) |

The script resolves both values with the `:-` form, so an empty override behaves the same as an unset one. `HOME` is consulted only when the corresponding override is unset or empty. Both variables are read once per invocation. The hook keeps no state between requests.

Requirements, as stated in the README and enforced by the script:

- Claude Code with the `PermissionRequest` hook event.
- `jq` on `PATH`. If `jq` is missing or cannot parse the hook input, the tool name is empty, the hook exits without output, and the request prompts.
- `bash` 4 or newer. The README gives this requirement for the `[[ =~ ]]` regex match. The script has no explicit version check. Its shebang is `#!/usr/bin/env bash`.
- `HOME` must be set when `CLAUDE_SETTINGS` or `CLAUDE_PERMISSIONS_LOG` is unset or empty. The script runs under `set -u`, so an unset `HOME` in that case aborts the script before it prints anything, and the request prompts.

## Log retention (optional)

The README's log-retention snippet is optional and is written as a shell command body for a `SessionStart` hook. The README shows only the command body, not the surrounding hook JSON. Wire it in with the same hook structure as step 2, under the `SessionStart` event.

The snippet keeps only lines whose `ts` is on or after a cutoff seven days back. It computes the cutoff with BSD `date -v-7d +%Y-%m-%d` and falls back to GNU `date -d '7 days ago' +%Y-%m-%d`. It writes the filtered output to a file from `mktemp` and then moves that file over the log.

Things to know before using it:

- The snippet hardcodes `$HOME/.claude/permissions.log`. It ignores `CLAUDE_PERMISSIONS_LOG`, so if the log path is overridden, the pruning targets the wrong file.
- The comparison is a string comparison on `ts`, which works because `ts` begins with a `YYYY-MM-DD` date. The hook writes `ts` in UTC (`date -u`), while the cutoff uses the local date, so entries near the boundary can be pruned a day early or late depending on the machine's timezone.
- The jq filter's failure is suppressed with `|| true`, and the file is moved over the log regardless. A jq failure can therefore replace the log with partial or empty content.
- The snippet depends on the timestamp format in [Audit log](../domain/audit-log.md). If that format changes, update the snippet in the same change.

## Behavior when misconfigured

- Missing settings file: every request prompts, because the hook exits without output.
- Malformed JSON in settings: every request prompts. The `jq empty` check runs before any rules are read, so the hook does not approve everything in this case.
- Valid JSON whose `permissions.deny` or `permissions.ask` value is not an array: that key yields no rules, because the jq iteration is guarded with `?`. That key then cannot block any request. Check the shape of these arrays when a rule seems to be ignored.
- Unknown or malformed rule entries: skipped, and valid entries still apply.
- Audit logging is best effort. The allow JSON is printed before the log entry is appended, and append errors are suppressed. An unwritable log path, such as a missing `~/.claude` directory, does not change the allow decision. It only means no log entry is written.
- Any unexpected failure before the allow line results in no output, which falls back to the normal prompt. The hook has an ERR trap that exits 0 and runs with `set -euo pipefail`.

These fallbacks are described in [Hook decision flow](../architecture/hook-decision-flow.md).

## Change guidance

- The README is the user-facing source for these steps. If a change alters the hook JSON shape, the timeout, the install path, or an environment variable, update the README and this page together.
- The `hooks` snippet uses `PermissionRequest` with `"type": "command"`. Changing the event name breaks registration silently, because the hook would never be invoked.
- If a change adds or renames an environment override, update the log-retention snippet too, since it currently hardcodes the default log path.
- Do not document or suggest storing secrets in these files. The hook only reads deny and ask rule strings.

## Focused validation

- `bash -n auto-approve-safe.sh` checks syntax with no output on success.
- `./test-auto-approve.sh` exercises the environment overrides. The missing and malformed settings cases and the rule-matching fixtures set `CLAUDE_SETTINGS` to temporary files, and the log test sets `CLAUDE_PERMISSIONS_LOG`. Several other approve and prompt cases do not set `CLAUDE_SETTINGS`, so their results depend on the local `~/.claude/settings.json`. See [Test suite](../testing/test-suite.md).
- Installation itself (creating `~/.claude/hooks/`, copying the script, and editing the real `settings.json`) is a user-machine step and has no automated check in this repository.

## Related pages

- [Architecture overview](../architecture/overview.md) places the installed hook in the Claude Code flow.
- [Hook decision flow](../architecture/hook-decision-flow.md) explains the fallbacks summarized above.
- [Audit log](../domain/audit-log.md) documents the log format that the retention snippet depends on.
- [Quickstart](../quickstart.md) gives the entry path into the wiki.
- [Test suite](../testing/test-suite.md) explains how the test harness sets the environment overrides.
