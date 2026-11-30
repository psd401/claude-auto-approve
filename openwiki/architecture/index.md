# Files

- [Design History and Rationale](design-history.md) - Why the hook is a deny-gate and why each current guard exists, with the code comments, tests, and workflow comments that support each rationale; commit-level history is marked where it cannot be verified from this checkout.
- [Hook Decision Flow](hook-decision-flow.md) - How auto-approve-safe.sh turns a Claude Code PermissionRequest into an allow decision or a silent fallback to the normal prompt, including every early exit, the Bash whitespace trim, and the fail-safe paths.
- [Architecture Overview](overview.md) - System-level map of the claude-auto-approve PermissionRequest hook, its runtime components (hook script, settings.json rule source, permissions.log audit trail, test harness) and the four GitHub Actions callers that surround the repository, with the runtime request sequence.
