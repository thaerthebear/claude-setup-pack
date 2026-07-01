# Connect Claude to your tools (MCP)

Out of the box, Claude is stuck in the chat — it can't see your database, docs, or APIs.
**MCP servers** wire it to your real systems so it acts on your actual data instead of guessing.

## Add one (project-scoped)

Create `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres", "postgresql://USER:PASS@HOST/DB"]
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"]
    }
  }
}
```

Or from the CLI:

```bash
claude mcp add postgres -- npx -y @modelcontextprotocol/server-postgres "postgresql://..."
claude mcp list
```

## Rules
- **Never** put real secrets in a committed `.mcp.json` — use env vars, keep it gitignored.
- Start with **read-only** access; widen only when you trust the flow.
- Popular servers: Postgres, SQLite, Filesystem, GitHub, Slack, Puppeteer, plus anything you build.

More: https://modelcontextprotocol.io
