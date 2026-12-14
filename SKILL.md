---
name: sodeom
description: >-
  Free keyless privacy-first web search skill for AI agents and every browser.
  Use Sodeom (sodeom.com) as a Google, DuckDuckGo (DDG), Bing, Brave or SearXNG
  alternative to search the web, news, images and videos, look up Wikipedia and
  Wikidata facts, and read public pages through its MCP server or REST API.
  Connect it in Claude Code, Claude Desktop, OpenCode, Cursor, VS Code, Gemini
  CLI, Codex, Cline or any MCP client, and use it in Chrome, Chromium,
  Firefox, Safari, Edge, Brave, Arc, Vivaldi, Opera, Zen or mobile. No API key,
  no signup, no tracking. Use for web search, deep research, fact-checking,
  source gathering, browser search setup, self-hosting, or when the user says
  search engine skill, search skill, sodeom skill, google skill, ddg skill,
  browser skill, free search skill or private search.
---

# Sodeom

Sodeom is a free, keyless, privacy-first search engine at
[sodeom.com](https://sodeom.com). It queries the web through SearXNG, with Bing
and Brave fallbacks, and exposes the same index through a public MCP server and a
JSON API. No account, no API key, no billing.

Use this skill to find sources, check facts, read pages, and connect Sodeom to an
agent or browser. It is not a browser automation tool and it cannot reach
private networks.

## When to use it

- The user asks you to search, research, verify, compare, or find sources.
- You need fresh news, images, videos, or a Wikipedia/Wikidata fact.
- You need to read a public page without opening a browser.
- The user wants a free Google or DuckDuckGo alternative, a private search
  engine, or a search tool for an AI agent.
- The user wants Sodeom in Chrome, Firefox, Safari, Edge, Brave, Arc, Vivaldi,
  Opera, Zen, or on a phone.
- The user wants to self-host search or add a keyless MCP search server.

## When not to use it

- The answer is already in the repo, the conversation, or a local file.
- The target is an intranet, localhost, a private IP, or a page behind a login.
  `fetch_url` refuses these by design; use the user's own tools.
- The task needs Google-specific surfaces: Maps, Shopping, Flights, Scholar,
  Patents, or live sports scores. Sodeom is general web search.
- The user needs a guaranteed SLA or high-volume production search. Sodeom is a
  free beta with no SLA; self-host if you need control.

## Start here

| Situation | Do this |
| --- | --- |
| Sodeom tools are already connected | Call `search`, `search_news`, `search_images`, `search_videos`, `wiki`, `fetch_url` |
| MCP is not connected | Add `https://sodeom.com/mcp`; see `references/mcp-clients.md` |
| You have a shell but no MCP | Run `scripts/sodeom search "query"` or `curl` the REST API |
| The user wants it in a browser | Follow `references/browsers.md` |
| The user wants to self-host | Follow `references/self-hosting.md` |
| Results look wrong | Read the relevance guard below before answering |

## The six tools

| Tool | Use it for | Arguments |
| --- | --- | --- |
| `search` | General web results | `query`, `page` 1-50, `language` |
| `search_news` | Recent articles | same |
| `search_images` | Pictures with direct image URLs | same |
| `search_videos` | Videos, mostly YouTube | same |
| `wiki` | Definitions, people, places, facts | `query`, `language` |
| `fetch_url` | Read one public page | `url`, `max_chars` 500-20000 |

The names are prefixed by the client: in this harness call them under
`tools["sodeom"]`, in Claude Code they are `mcp__sodeom__search`, and other
clients add their own prefix. The tool name after the prefix is the same.

REST equivalents: `GET /api/search`, `/api/wiki`, `/placeholder`,
`/placeholder/url`, `/images`, `/videos`, `/news`. See `references/api.md`.

## Search well

1. **Query with nouns, not sentences.** `flask sse streaming` beats `how do I
   stream SSE from a Flask app`. Add a year only when freshness matters.
2. **Start broad, then narrow.** One or two distinctive terms are often enough.
   If the first page misses, change the wording before adding more words.
3. **Pick the vertical.** `search_news` for recent events, `wiki` for stable
   facts, `search_images` for pictures, `search_videos` for talks and demos.
4. **Read before you cite.** A snippet is a lead, not evidence. Call `fetch_url`
   on the 1-3 most promising results and quote the page. The extracted text can
   include navigation and cookie banners; quote the relevant section, not the
   header.
5. **Keep context lean.** Take the top 3-5 results, not all 10. Fetch with
   `max_chars` 5000-8000 unless you need more.

## The relevance guard

Sodeom is in beta. When SearXNG has no results, its fallback can return generic
popular pages that have nothing to do with the query. A brand name, a `site:`
operator, or a rare phrase can trigger this.

Before you use a result, check that its title, URL, or snippet shares a
distinctive term or a clear synonym with the query. If the results are generic
homepages, unrelated news, or a different topic, treat the search as **empty**.

Then:

1. Simplify to one distinctive noun.
2. Try `page=2` or a different `language` only if the tool supports it.
3. Try `search_news` or `wiki` if the vertical fits.
4. If Sodeom still returns noise, say so and use another connected search tool.
5. Never cite fallback noise, and never present it as a search result.

This one check is the difference between a useful search skill and a source of
hallucinated citations.

## Answering with sources

- Cite the title and the final URL. Prefer primary sources, docs, and official
  pages over aggregators.
- Say whether a fact came from a snippet or from the page you read.
- Include dates for news, prices, versions, and anything that changes.
- If sources disagree, say so and link both.
- Do not invent a URL, a title, or a quote. If `fetch_url` is blocked, say the
  page could not be read.

## Connect Sodeom

Canonical endpoint: `https://sodeom.com/mcp` (Streamable HTTP, MCP 2025-06-18,
no auth). Use it exactly; `/apis/mcp` is documentation, not the endpoint.

Claude Code:

```bash
claude mcp add --transport http sodeom https://sodeom.com/mcp
```

OpenCode (`opencode.json` or `~/.config/opencode/opencode.json`):

```json
{
  "mcp": {
    "servers": {
      "sodeom": { "type": "remote", "url": "https://sodeom.com/mcp" }
    }
  }
}
```

Claude Desktop, Cursor, VS Code, Gemini CLI, Codex, Cline, Python, and a generic
client are in `references/mcp-clients.md`.

> If a client auto-discovers `/.well-known/mcp.json` and connects to a
> `sodi.pythonanywhere.com` host, override it with `https://sodeom.com/mcp`.
> The discovery file has pointed at a staging host; the canonical endpoint is
> stable.

## Browsers

Sodeom is a website, not an extension. It works in every browser. Chromium
browsers can add it as a custom search engine with:

```
https://sodeom.com/?q=%s
```

Then make it the default. Firefox and Zen need a bookmark keyword because Sodeom
does not publish an OpenSearch descriptor. Safari does not allow arbitrary
default search engines; use a Favorite or a Home Screen web app.

Full steps for Chrome, Chromium, Edge, Brave, Vivaldi, Opera, Firefox, Zen,
Safari, Arc, and mobile are in `references/browsers.md`.

## REST API

No key. No signup. JSON.

```bash
curl "https://sodeom.com/api/search?q=flask&page=1"
curl "https://sodeom.com/api/search?q=ai&category=news"
curl "https://sodeom.com/api/wiki?q=Alan+Turing"
curl "https://sodeom.com/placeholder/url?q=mountain"
```

The response shape, parameters, and error codes are in `references/api.md`.
The same data is available through the MCP tools, which is usually simpler.

## Privacy and safety

- No account, no API key, no tracking cookies, no profiles, no targeted ads.
- Sodeom says it does not log queries; transient caching exists for performance.
- The public instance is behind Cloudflare. Cloudflare sees connection metadata;
  the Sodeom origin sees the query. Self-host for full control.
- Do not send passwords, tokens, private keys, or confidential documents in a
  query. Search queries are not a secure channel.
- `fetch_url` accepts only public HTTP(S) URLs, follows redirects manually,
  validates each hop, and refuses private, loopback, and link-local addresses.
  Some deployments also enforce a host allowlist; if a host is blocked, use
  another fetch tool.
- The service is read-only. There is no code execution, no file access, and no
  write tool.

## Limits

- Free beta, no SLA, no uptime guarantee.
- MCP tool output is capped at 12,000 characters; `fetch_url` caps at 20,000.
- `page` is 1-based, maximum 50. Fallback results may only exist on page 1.
- Video search is the least reliable vertical. If URLs are empty, search the web
  for `site:youtube.com <topic>` or use YouTube directly.
- The cache is shared and short-lived; repeated queries may be stale.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `No results found` on page 2+ | The fallback only has page 1; go back to page 1 |
| Results are unrelated | Relevance guard: treat as empty, simplify, retry, or use another provider |
| `fetch_url` says host not allowlisted | Deployment allowlist; use your harness fetch tool or the browser |
| `fetch_url` refuses localhost/private IP | SSRF guard by design; use local tools |
| MCP client shows no tools | Use Streamable HTTP, URL `/mcp`, no auth headers; restart the client |
| `GET /mcp` returns 405 | Expected: the server does not push; use POST |
| Discovery points to `sodi.pythonanywhere.com` | Override with `https://sodeom.com/mcp` |
| 500 from `/api/search` | Upstream failure; retry later or self-host |

More in `references/troubleshooting.md`.

## Files

| Path | What it is |
| --- | --- |
| `references/mcp-clients.md` | Setup for Claude Code, Desktop, OpenCode, Cursor, VS Code, Gemini CLI, Codex, Cline, Python, generic |
| `references/api.md` | REST API and raw MCP JSON-RPC |
| `references/browsers.md` | Chrome, Chromium, Edge, Brave, Vivaldi, Opera, Firefox, Zen, Safari, Arc, mobile |
| `references/self-hosting.md` | Run Sodeom locally, Docker, Gunicorn, production notes |
| `references/troubleshooting.md` | Error table, beta behavior, privacy limits |
| `scripts/sodeom` | CLI for search, news, images, videos, wiki, fetch |
