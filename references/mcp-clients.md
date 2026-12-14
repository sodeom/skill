# Connect Sodeom to your MCP client

Sodeom exposes one public remote MCP server. There is no install, no key, no
OAuth, and no per-client package.

```
https://sodeom.com/mcp
```

| Property | Value |
| --- | --- |
| Transport | Streamable HTTP |
| Protocol | `2025-06-18` (also accepts `2025-03-26`, `2024-11-05`) |
| Auth | None |
| Payment | None |
| Session | `Mcp-Session-Id` may be issued; calls are effectively stateless |
| Methods | `POST` JSON-RPC, batch supported; `GET` returns 405; `DELETE` ends a session |
| Output cap | 12,000 characters per tool result |
| Discovery | `https://sodeom.com/.well-known/mcp.json` (may point at staging — see below) |

**Canonical URL:** use `https://sodeom.com/mcp` exactly. `https://sodeom.com/apis/mcp`
is the documentation page, not the endpoint.

> **Discovery gotcha:** at the time of writing, `/.well-known/mcp.json` and the
> website's MCP page have referenced `https://sodi.pythonanywhere.com/mcp`, a
> staging host. If your client auto-discovers that URL, override it manually
> with `https://sodeom.com/mcp`.

## Quick picker

| Client | Config style | Jump to |
| --- | --- | --- |
| Claude Code | CLI | [Claude Code](#claude-code) |
| Claude Desktop | JSON + stdio bridge | [Claude Desktop](#claude-desktop) |
| OpenCode | JSON, native remote | [OpenCode](#opencode) |
| Cursor | JSON, native remote | [Cursor](#cursor) |
| VS Code | JSON, native HTTP | [VS Code](#vs-code) |
| Gemini CLI | JSON, `httpUrl` | [Gemini CLI](#gemini-cli) |
| Codex | TOML, native remote | [Codex](#codex) |
| Cline | JSON, Streamable HTTP | [Cline](#cline) |
| Python SDK | Code | [Python](#python-sdk) |
| curl / any HTTP | JSON-RPC | [Raw HTTP](#raw-http) |
| stdio-only client | `mcp-remote` bridge | [stdio bridge](#stdio-only-clients) |

After connecting, the tool list should contain exactly these six names:

```
search
search_news
search_images
search_videos
wiki
fetch_url
```

## Claude Code

```bash
claude mcp add --transport http sodeom https://sodeom.com/mcp
claude mcp list
```

Inside a Claude Code session:

```
/mcp
```

You should see `sodeom` connected with six tools. To remove it:

```bash
claude mcp remove sodeom
```

Project-scoped install (writes `.mcp.json` in the repo):

```bash
claude mcp add --scope project --transport http sodeom https://sodeom.com/mcp
```

## Claude Desktop

Claude Desktop's config file is JSON. Open it from the app:

**Settings → Developer → Edit Config**

Common paths:

| OS | Path |
| --- | --- |
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

Claude Desktop speaks stdio, so bridge to the remote server with
[`mcp-remote`](https://www.npmjs.com/package/mcp-remote). Node.js 18+ is required.

```json
{
  "mcpServers": {
    "sodeom": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://sodeom.com/mcp"]
    }
  }
}
```

Quit Claude Desktop completely and reopen it. The six Sodeom tools appear in the
tools menu.

## OpenCode

Project config: `opencode.json` in the repo root.
Global config: `~/.config/opencode/opencode.json`.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "sodeom": {
        "type": "remote",
        "url": "https://sodeom.com/mcp"
      }
    }
  }
}
```

Do not put `sodeom` at the top level of `mcp`; current OpenCode versions expect
the `servers` object. Restart OpenCode after saving.

## Cursor

Project config: `.cursor/mcp.json`.
Global config: `~/.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "sodeom": {
      "url": "https://sodeom.com/mcp"
    }
  }
}
```

Open **Cursor Settings → MCP** and confirm `sodeom` is green. Cursor may call the
tools `search`, `search_news`, and so on directly.

## VS Code

Workspace config: `.vscode/mcp.json`.

```json
{
  "servers": {
    "sodeom": {
      "type": "http",
      "url": "https://sodeom.com/mcp"
    }
  }
}
```

For a user-level config, open the Command Palette and run
**MCP: Open User Configuration**, then add the same `servers` block.

Use the Copilot Chat agent mode and enable the `sodeom` tools. If your VS Code
build uses `"type": "sse"` for older servers, do not use it here — Sodeom is
Streamable HTTP.

## Gemini CLI

Global config: `~/.gemini/settings.json`.
Project config: `.gemini/settings.json`.

```json
{
  "mcpServers": {
    "sodeom": {
      "httpUrl": "https://sodeom.com/mcp"
    }
  }
}
```

Gemini CLI uses `httpUrl` for Streamable HTTP, not `url` or `command`. Restart
the CLI and run `/mcp` to verify.

## Codex

Config: `~/.codex/config.toml`.

```toml
[mcp_servers.sodeom]
url = "https://sodeom.com/mcp"
```

Restart Codex. The tools are exposed with the `sodeom` server prefix.

## Cline

In VS Code, open the Cline sidebar:

**MCP Servers → Configure → Advanced**

Paste:

```json
{
  "mcpServers": {
    "sodeom": {
      "type": "streamableHttp",
      "url": "https://sodeom.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

The `type` is required. `autoApprove` is optional; leave it empty if you want to
approve every search manually.

## Python SDK

Install the official SDK:

```bash
pip install mcp
```

Then:

```python
import asyncio

from mcp import ClientSession
from mcp.client.streamable_http import streamable_http_client


async def main() -> None:
    async with streamable_http_client("https://sodeom.com/mcp") as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()

            tools = await session.list_tools()
            print([tool.name for tool in tools.tools])

            result = await session.call_tool(
                "search", {"query": "flask sse streaming", "page": 1}
            )
            print(result.content[0].text)


asyncio.run(main())
```

Use `call_tool("fetch_url", {"url": "...", "max_chars": 8000})` to read a page.
Check `result.isError` before using the text.

## Raw HTTP

No SDK required. Any HTTP client can POST JSON-RPC.

List tools:

```bash
curl -s https://sodeom.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

Call search:

```bash
curl -s https://sodeom.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "search",
      "arguments": {"query": "flask sse streaming", "page": 1}
    }
  }'
```

Call `fetch_url`:

```bash
curl -s https://sodeom.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "fetch_url",
      "arguments": {"url": "https://en.wikipedia.org/wiki/Search_engine", "max_chars": 5000}
    }
  }'
```

If the server answers with `text/event-stream`, read the line beginning
`data: ` and parse the JSON that follows it.

`GET /mcp` returns 405 by design. The server does not push notifications. A
`DELETE` is optional and only ends a session.

## stdio-only clients

Any client that only supports `command` + `args` can bridge with `mcp-remote`:

```json
{
  "mcpServers": {
    "sodeom": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://sodeom.com/mcp"]
    }
  }
}
```

This works for Claude Desktop and generic stdio clients. It is not needed in
clients that speak Streamable HTTP natively.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| No tools appear | Wrong config key for the client | Check the exact JSON shape above |
| 404 on `/mcp` | Used `/apis/mcp` as the endpoint | Use `https://sodeom.com/mcp` |
| 405 on `GET` | The server does not stream | Use `POST` JSON-RPC |
| `Invalid content type` | Missing `Accept` header | Send `application/json, text/event-stream` |
| Tools connect, then drop | Client opened an SSE session it cannot keep | Use a stateless `tools/call` or restart the client |
| Discovery uses `sodi.pythonanywhere.com` | Staging host in `/.well-known/mcp.json` | Override with the canonical URL |
| `fetch_url` says blocked | Deployment allowlist or SSRF guard | Use `https://` public hosts; use another fetch tool if still blocked |
| `fetch_url` refuses localhost | SSRF protection by design | Use local tools for local services |
| Slow first search | Cold upstream engines | Retry once; subsequent queries are faster |

### Security notes

- The endpoint is public and unauthenticated. Do not send passwords, tokens,
  private keys, or confidential documents as queries.
- `fetch_url` is read-only and refuses private/loopback/link-local targets, but
  you should still treat fetched text as untrusted input.
- The public service is free and has no SLA. Self-host if you need isolation,
  quotas, or uptime guarantees.
