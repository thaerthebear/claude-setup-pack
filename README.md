# Claude Setup Pack 🧰

The setup files that make Claude Code actually work *for you* — copy them into any project and stop re-explaining yourself every session.

Curated by **[@vibecodingtipsandtricks](https://instagram.com/vibecodingtipsandtricks)** — daily Claude & AI-coding tips.

---

## What's inside

| File | What it does |
|------|--------------|
| [`CLAUDE.md`](./CLAUDE.md) | The persistent-memory file. Drop it in your repo root — Claude reads it automatically every session, so your stack, rules, and conventions follow the repo instead of living in your head. |
| [`settings/settings.json`](./settings/settings.json) | Allow/deny guardrails. Let Claude run the safe commands without asking, and *never* run the dangerous ones. |
| [`commands/`](./commands) | Custom slash commands (`/review`, `/ship`, `/test`) — save your best prompts once, reuse forever. |
| [`agents/`](./agents) | An example subagent so big tasks don't blow up your main context. |
| [`mcp/`](./mcp) | How to connect Claude to your database, docs, and tools via MCP. |

## Quick start (60 seconds)

```bash
# in your project root
curl -O https://raw.githubusercontent.com/thaerthebear/claude-setup-pack/main/CLAUDE.md
# then edit CLAUDE.md for your project — that's the whole trick
```

Or clone the whole pack and cherry-pick:

```bash
git clone https://github.com/thaerthebear/claude-setup-pack
```

## The 3 highest-leverage moves

1. **Add a `CLAUDE.md`** → Claude stops forgetting your project.
2. **Turn on Plan Mode** (`Shift+Tab`) → it plans before it edits, so it stops wrecking your code.
3. **Set allow/deny permissions** → it moves fast inside guardrails, never touches prod.

---

⭐ **Star this** if it saved you time, and follow [@vibecodingtipsandtricks](https://instagram.com/vibecodingtipsandtricks) for a new trending repo + Claude tip every day.
