# claude-setup-pack — STATUS

**Updated:** 2026-07-06

Reviewed 2026-07-06 — see AUDIT-2026-07-06.md (7 findings: 0 CRIT / 1 HIGH / 2 MED / 4 LOW).

## Done
- Shipped v1 (commit 7db286c, branch `main`, tree clean): `CLAUDE.md` template, `settings/settings.json` allow/deny guardrails, slash commands (`/review`, `/ship`, `/test`), `agents/code-reviewer.md` subagent, `mcp/README.md` connect guide, README, MIT LICENSE, `.gitignore`.
- Defensive audit complete: no committed secrets, no bypass/auto-approve defaults, no wildcard allow-list, no shell hooks.

## In progress
- Nothing active.

## Next (from audit, riskiest first)
- HIGH: stop overselling deny-list in README — Bash rules are best-effort prefix guards, not a security boundary (`settings/settings.json:12-20`).
- MED: remove no-op `Bash(:* --prod)` rule (`settings/settings.json:16`).
- MED: env/secret deny covers only the Read tool, not `cat .env` via Bash (`settings/settings.json:17-19`).
- LOW: MCP example should use `${ENV}` refs not inline creds; drop `Bash` from the reviewer subagent; pin `npx` versions; `git branch --unset-upstream`.

## Blockers
- None.

## Canonical docs
- AUDIT-2026-07-06.md — full findings, failure scenarios, and one-line fixes.
- README.md — user-facing pack overview and quick start.
