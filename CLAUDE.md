# Personal-LLM-prompts

Project kind: do the work (not a passion project).

Plugin manifest (`.claude-plugin/plugin.json`):
- Leave out `version`. Without it, installed users get every commit as an update; a pinned version freezes them until it's bumped. `claude plugin validate` warns about that, about this CLAUDE.md (it's for working on the repo, not plugin context) and about a missing icon; ignore all three.
- A new folder under `skills/career/` must also be added to `skills` there, or its skills never load. Run `claude plugin validate .` after changing either.

Tests, after changing the go-wide scripts:
- `TMPDIR=~/.cache/agent-tmp sh skills/go-wide/tests/test-budget` checks the memory budget arithmetic against fake cgroups.
- `TMPDIR=~/.cache/agent-tmp sh skills/go-wide/tests/test-memjob` checks admission through the shared ledger (stubbed systemd-run, private ledger).
- `sh skills/go-wide/tests/test-capagent` needs a systemd user session and only touches a throwaway process tree.
