![Sodeom — free private search engine skill for AI agents and every browser](https://raw.githubusercontent.com/sodeom/sodeom/main/static/hero.gif)

# Sodeom Search Skill

**Free, keyless, privacy-first web search for AI agents and every browser.**

[![Free](https://img.shields.io/badge/free-no%20api%20key-2ea44f)](https://sodeom.com)
[![MCP](https://img.shields.io/badge/MCP-2025--06--18-6f42c1)](https://sodeom.com/apis/mcp)
[![REST API](https://img.shields.io/badge/REST-JSON-0b7285)](https://sodeom.com/apis/search)
[![License](https://img.shields.io/badge/skill-MIT-blue)](LICENSE)
[![Sodeom](https://img.shields.io/badge/sodeom-GPLv3-orange)](https://github.com/sodeom/sodeom)

[Sodeom](https://sodeom.com) is an independent, privacy-first meta search engine.
It has no accounts, no API keys, no query profiles, no tracking cookies, and no
targeted ads. This repository packages Sodeom as a professional agent skill: a
short `SKILL.md`, deep references, and a dependency-free CLI.

Use it for a **search engine skill**, **search skill**, **Sodeom skill**,
**Google skill**, **DDG skill**, **browser skill**, or **free search skill** — in
Claude Code, Claude Desktop, OpenCode, Cursor, VS Code, Gemini CLI, Codex, Cline,
or any MCP client, and in Chrome, Chromium, Firefox, Safari, Edge, Brave, Arc,
Vivaldi, Opera, Zen, and on mobile.

**Try it:** [sodeom.com](https://sodeom.com) ·
**MCP:** `https://sodeom.com/mcp` ·
**Docs:** [MCP](https://sodeom.com/apis/mcp) · [API](https://sodeom.com/apis/search) ·
**Source:** [sodeom/sodeom](https://github.com/sodeom/sodeom) · [sodeom/mcp](https://github.com/sodeom/mcp)

---

## Why this skill exists

Every agent needs search. Most search APIs need a key, a card, an account, or a
contract. Sodeom is the free layer: one public MCP endpoint and one public JSON
API, no signup, no billing, no tracking. This skill teaches an agent to use it
well — and, just as important, to notice when the beta backend returns noise
instead of results.

It is not a wrapper around Google. Sodeom runs SearXNG against multiple engines,
including Brave, Bing, DuckDuckGo, Wikipedia, Wikidata, and YouTube, with a Bing
RSS → Brave relay fallback. The public instance is free; the source is GPLv3, so
you can self-host the whole stack.

## What the skill does

| Capability | What you get |
| --- | --- |
| **Web search** | General results with titles, URLs, snippets, engines, and pagination |
| **News search** | Recent articles for current events and monitoring |
| **Image search** | Direct image URLs plus page links when available |
| **Video search** | Video results, mostly YouTube; least reliable vertical |
| **Wiki lookup** | Wikipedia and Wikidata facts without scraping |
| **Page reading** | `fetch_url` extracts public pages with SSRF protection |
| **Browser setup** | Exact steps to make Sodeom a default or keyword search |
| **Agent setup** | Verified configs for ten MCP clients |
| **Self-hosting** | Local, Docker, Gunicorn, env vars, production checklist |
| **Failure handling** | A relevance guard for beta fallback noise |

## Screenshots

| Search | News |
| --- | --- |
| ![Sodeom web search results](https://raw.githubusercontent.com/sodeom/sodeom/main/docs/screenshots/search.png) | ![Sodeom news search results](https://raw.githubusercontent.com/sodeom/sodeom/main/docs/screenshots/news.png) |

| Home | API docs |
| --- | --- |
| ![Sodeom privacy-first home page](https://raw.githubusercontent.com/sodeom/sodeom/main/docs/screenshots/home.png) | ![Sodeom REST API documentation](https://raw.githubusercontent.com/sodeom/sodeom/main/docs/screenshots/apis.png) |

| MCP server docs | MCP demo |
| --- | --- |
| ![Sodeom MCP server documentation for AI agents](https://raw.githubusercontent.com/sodeom/sodeom/main/docs/screenshots/mcp.png) | ![Sodeom MCP server demo](https://raw.githubusercontent.com/sodeom/mcp/main/assets/demo.gif) |

## How it works

```mermaid
flowchart LR
  U[Agent or browser] -->|MCP / REST / HTTPS| S[Sodeom]
  S --> X[SearXNG]
  X --> B[Brave]
  X --> D[DuckDuckGo]
  X --> G[Bing]
  X --> W[Wikipedia / Wikidata]
  X --> Y[YouTube]
  F[Bing RSS to Brave relay] -.-> S
  S --> R[Results, news, images, videos, wiki, page text]
```

The skill routes every request through the cheapest reliable path:

```mermaid
flowchart TD
  A[Search request] --> B{Sodeom connected?}
  B -- yes --> C[Call the MCP tool]
  B -- no --> D[Use the CLI or REST API]
  C --> E{Results relevant?}
  D --> E
  E -- no --> F[Simplify, change vertical, or use another provider]
  E -- yes --> G[Fetch the best pages and cite them]
  F --> G
```

One search, end to end:

```mermaid
sequenceDiagram
  participant A as Agent
  participant S as Sodeom MCP
  participant X as SearXNG
  participant E as Upstream engines
  A->>S: tools/call search
  S->>X: query
  X->>E: fan-out
  E-->>X: results
  X-->>S: normalized results
  S-->>A: text + isError
  A->>S: tools/call fetch_url
  S-->>A: readable page text
```

## Install the skill

### OpenCode

```bash
mkdir -p ~/.config/opencode/skills
ln -sfn "$PWD" ~/.config/opencode/skills/sodeom
```

Restart OpenCode, then ask it to use the `sodeom` skill. If you use the managed
skills directory instead:

```bash
mkdir -p ~/.agents/skills
ln -sfn "$PWD" ~/.agents/skills/sodeom
```

### Claude Code and other agents

Copy this folder into the harness's skills directory, or symlink it:

```bash
mkdir -p ~/.claude/skills
ln -sfn "$PWD" ~/.claude/skills/sodeom
```

For any agent that supports `SKILL.md`, point it at this folder. The frontmatter
is standard YAML: `name` plus a keyword-rich `description`.

### Optional CLI

```bash
chmod +x scripts/sodeom
ln -sfn "$PWD/scripts/sodeom" ~/.local/bin/sodeom
sodeom search "flask sse streaming"
```

The CLI uses only the Python 3.10+ standard library. No `pip install`, no key.

### Verify

```bash
sodeom --help
sodeom search "python argparse" --json | head
```

## Connect Sodeom as MCP

Sodeom speaks Streamable HTTP at `https://sodeom.com/mcp`. No auth header, no
OAuth, no key. It accepts MCP `2025-06-18` (and older `2025-03-26` and
`2024-11-05`) and is stateless enough that a raw `tools/call` works.

| Client | Setup |
| --- | --- |
| **Claude Code** | `claude mcp add --transport http sodeom https://sodeom.com/mcp` |
| **Claude Desktop** | `npx -y mcp-remote https://sodeom.com/mcp` in `claude_desktop_config.json` |
| **OpenCode** | `mcp.servers.sodeom = { "type": "remote", "url": "https://sodeom.com/mcp" }` |
| **Cursor** | `.cursor/mcp.json` → `mcpServers.sodeom.url` |
| **VS Code** | `.vscode/mcp.json` → `servers.sodeom = { "type": "http", "url": ... }` |
| **Gemini CLI** | `settings.json` → `mcpServers.sodeom.httpUrl` |
| **Codex** | `~/.codex/config.toml` → `[mcp_servers.sodeom]` + `url` |
| **Cline** | `type: "streamableHttp"` + `url` |
| **Python** | `mcp.client.streamable_http.streamable_http_client` |
| **curl / any HTTP client** | POST JSON-RPC to `https://sodeom.com/mcp` |

OpenCode, in `opencode.json`:

```json
{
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

Claude Code:

```bash
claude mcp add --transport http sodeom https://sodeom.com/mcp
claude mcp list
```

Full JSON for every client, the `mcp-remote` bridge, and troubleshooting are in
[`references/mcp-clients.md`](references/mcp-clients.md).

> **Discovery gotcha:** `https://sodeom.com/.well-known/mcp.json` has pointed at
> `sodi.pythonanywhere.com`, a staging host. Always use
> `https://sodeom.com/mcp` and override auto-discovery if your client follows it.

## Use Sodeom in every browser

Sodeom is a website, not a browser extension. It works everywhere; making it the
**default** search engine depends on what the browser allows.

| Browser | Default search engine? | How |
| --- | --- | --- |
| **Chrome / Chromium** | Yes | `chrome://settings/searchEngines` → Add → URL below → Make default |
| **Edge** | Yes | `edge://settings/searchEngines` → Add → Make default |
| **Brave** | Yes | `brave://settings/searchEngines` → Add → Make default |
| **Vivaldi** | Yes | Settings → Search → Add → URL below |
| **Opera** | Yes | Settings → Search → Manage search engines → Add |
| **Firefox** | Via bookmark keyword | Bookmark Sodeom, edit URL and keyword, type `s query` |
| **Zen** | Via bookmark keyword | Same Firefox method |
| **Safari** | No arbitrary default | Add a Favorite or a Home Screen web app |
| **Arc** | Varies by build | Use the site or a pinned tab; Chromium site search where exposed |
| **Mobile** | Add to Home Screen | Chrome/Firefox/Safari share sheet |

The URL pattern for Chromium-style custom search engines:

```
https://sodeom.com/?q=%s
```

Firefox and Zen do not get an OpenSearch descriptor from Sodeom, so the bookmark
keyword is the reliable route. Safari does not let you set an arbitrary default
search engine; a Favorite or Home Screen shortcut is the honest workaround.

Step-by-step instructions, including search shortcuts for images, news, videos,
and wiki, are in [`references/browsers.md`](references/browsers.md).

## The six MCP tools

| Tool | Purpose | Parameters |
| --- | --- | --- |
| `search` | General web results | `query` (required), `page` 1-50, `language` |
| `search_news` | Recent news | same |
| `search_videos` | Video results | same |
| `search_images` | Image results | same |
| `wiki` | Wikipedia / Wikidata | `query`, `language` |
| `fetch_url` | Read a public page | `url`, `max_chars` 500-20000 |

Tool output is capped at 12,000 characters per call. `fetch_url` defaults to
8,000 characters and never touches private, loopback, or link-local addresses.
Some deployments add a host allowlist; if a host is blocked, use the harness's
own fetch tool.

## Use it

Ask the agent in plain language:

- “Use the `sodeom` skill to research the latest Python release and cite the docs.”
- “Search Sodeom for `flask sse streaming`, then read the top two results.”
- “Find a picture of a mountain sunrise with Sodeom and give me the image URL.”
- “Use Sodeom's wiki tool for Alan Turing, then summarize the key dates.”

From a shell:

```bash
sodeom search "flask sse streaming"
sodeom news "ai regulation" --limit 5
sodeom images "mountain sunrise" --limit 5
sodeom videos "python tutorial" --limit 3
sodeom wiki "Alan Turing"
sodeom fetch "https://en.wikipedia.org/wiki/Search_engine" --max-chars 5000
sodeom tools
```

Add `--json` to any command for the raw response. The CLI is optional; the MCP
tools are the primary path.

## Search craft and the beta relevance guard

Good queries are short and noun-heavy. `flask sse streaming` beats a sentence.
Use `search_news` for freshness, `wiki` for stable facts, and `search_images` or
`search_videos` only when the user wants media.

**Read this before trusting results.** Sodeom is in beta. When its upstream
engines return nothing, the fallback can surface generic popular pages that have
nothing to do with the query. A brand name, a `site:` operator, or a rare phrase
can trigger it.

Check that a result's title, URL, or snippet shares a distinctive term or clear
synonym with the query. If the output is generic homepages, unrelated news, or a
different topic, treat the search as empty. Simplify the query, try another
vertical, then fall back to another provider. Never cite fallback noise.

The same guard applies to video and image search, which are the least reliable
verticals. If video URLs are empty, search `site:youtube.com <topic>` or use
YouTube directly.

## Sodeom compared

Narrow, checkable differences — not a claim about overall quality:

| | Sodeom | Google | DuckDuckGo | Bing | Brave Search |
| --- | --- | --- | --- | --- | --- |
| Free to use | Yes | Yes, ad-supported | Yes | Yes | Yes |
| Public MCP server, no key | **Yes** | No | No | No | No |
| Public JSON search API, no key | **Yes** | No | No official search API | No | No |
| Open source, self-hostable | **Yes, GPLv3** | No | No | No | No |
| Account needed for API | **No** | Yes | No official search API | Yes | Yes |

As of December 2026. Verify current terms with each provider. Sodeom is an
independent project, not affiliated with any of these companies.

## FAQ

**Is Sodeom free?**
Yes. The public instance has no account, no key, and no payment. You can also
self-host it under GPLv3.

**Do I need an API key?**
No. The MCP server and the REST API are keyless.

**Is Sodeom a Google wrapper?**
No. It is an independent Flask app that queries SearXNG, which fans out to
multiple engines. Google is not the upstream.

**Is it a DuckDuckGo wrapper?**
No. DuckDuckGo is one of several upstream engines. Sodeom is not a DDG frontend.

**Is it really private?**
Sodeom says it does not log queries, create profiles, set tracking cookies, or
sell data. The public instance is behind Cloudflare, which sees connection
metadata. Self-host if you do not want a third party in the path.

**Does it work in Chrome, Firefox, and Safari?**
The website works in all three. Chrome, Chromium, Edge, Brave, Vivaldi, and Opera
can set it as the default search engine. Firefox and Zen need a bookmark keyword.
Safari cannot set an arbitrary default; use a Favorite or Home Screen app.

**Can I self-host it?**
Yes. The source is GPLv3: `git clone https://github.com/sodeom/sodeom` and follow
[`references/self-hosting.md`](references/self-hosting.md).

**Why do I sometimes get irrelevant results?**
Beta fallback behavior. Use the relevance guard above, simplify the query, try a
vertical, or use another provider. Do not cite the noise.

**Is this skill official?**
It is a community skill for Sodeom. It is not affiliated with Google,
DuckDuckGo, Microsoft, Brave, or any browser vendor.

## SEO keywords

This project is described by, and discoverable through, these terms:

**search engine skill · search skill · Sodeom skill · Google skill · DDG skill ·
DuckDuckGo skill · browser skill · free search skill · search skills free ·
private search skill · web search skill · AI search skill · agent search skill ·
MCP search server · search API skill · keyless search · no API key search ·
Google alternative · DuckDuckGo alternative · Bing alternative · Brave Search
alternative · SearXNG · self-hosted search · deep research skill ·
fact-checking skill · source gathering · Chrome search skill · Chromium search ·
Firefox search skill · Safari search skill · Edge search skill · Brave browser
search · Arc search · Vivaldi search · Opera search · Zen browser search ·
mobile search.**

## Self-host

```bash
git clone https://github.com/sodeom/sodeom
cd sodeom
bash start.sh
```

Python 3.10+, Flask, vendored SearXNG. Default ports: 9999 (Flask), 8888
(SearXNG), 8080 (proxy relay). Logs: `/tmp/searxng.log`, `/tmp/proxy.log`.
Docker and Gunicorn are supported. Set `FLASK_SECRET_KEY`, `SEARXNG_URL`, and the
other environment variables documented in
[`references/self-hosting.md`](references/self-hosting.md). Put TLS and a rate
limit in front of any public deployment.

## Project layout

```text
.
├── SKILL.md                    # agent-facing instructions
├── README.md                   # this file
├── LICENSE                     # MIT for the skill content
├── llms.txt                    # AI discovery summary
├── references/
│   ├── mcp-clients.md          # ten verified client configs
│   ├── api.md                  # REST + raw JSON-RPC
│   ├── browsers.md             # every browser, honest limits
│   ├── self-hosting.md         # local, Docker, production
│   └── troubleshooting.md      # errors and beta behavior
└── scripts/
    └── sodeom                  # stdlib CLI
```

## License and disclaimer

The **skill content** (prose, references, CLI) is MIT. See [LICENSE](LICENSE).
The **Sodeom server** is GPLv3. The **MCP integration guide** is MIT. Sodeom is
an independent project and this skill is not affiliated with Google, DuckDuckGo,
Microsoft, Brave, or any browser vendor. Search results belong to their
respective owners; cite the source, not this README.
