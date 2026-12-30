<img src="logo.png" alt="Beyond logo" width="96">

# Beyond MCP server

See how AI attackers see your website, from your own AI agent. Free, with no key and no account.

Beyond is a hosted service, so there is nothing to install. This repository holds the documentation only.

**Server address:** `https://beyonddot.ai/mcp` (Streamable HTTP, no authentication)

## What your agent can do

| Tool | What it does | Try asking |
|---|---|---|
| `scan_website` | Runs the free scan on a public website. Returns an Agent-Safe score from 0 to 100, the issues found and a link to the full report. | "Scan mystore.com for AI attack risks." |
| `get_scan_report` | Opens an earlier scan by its scan ID. | "Show me the results of that scan." |
| `look_up_agent` | Finds a bot, AI agent or AI attack tool in the [Beyond agent directory](https://beyonddot.ai/agents/), with a link to its page. | "What is GPTBot, and how do I check that it is real?" |

The scan looks only at public pages. It never logs in, submits forms or changes the site, and it usually takes under a minute.

## Connect

**Claude (web and desktop):** open the connector settings, add a custom connector, and paste `https://beyonddot.ai/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http beyond https://beyonddot.ai/mcp
```

**Cursor**, in `mcp.json`:

```json
{
  "mcpServers": {
    "beyond": { "url": "https://beyonddot.ai/mcp" }
  }
}
```

**VS Code**, in `.vscode/mcp.json`:

```json
{
  "servers": {
    "beyond": { "type": "http", "url": "https://beyonddot.ai/mcp" }
  }
}
```

Any other client that supports remote MCP servers works with the same address.

## Please note

- Scan only websites you own or have permission to test.
- Usage limits, the HTTP API and help with errors are on the [developers page](https://beyonddot.ai/developers/).
- Beyond is listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ai.beyonddot) as `ai.beyonddot/beyond`.

## Links

[Website](https://beyonddot.ai/) · [Free scan](https://beyonddot.ai/scan/) · [Privacy](https://beyonddot.ai/privacy/) · [Terms](https://beyonddot.ai/terms/) · hello@beyonddot.ai
