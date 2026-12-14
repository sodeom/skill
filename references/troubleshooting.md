# Troubleshooting Sodeom

Sodeom is a free beta. Some failures are client configuration; some are upstream
engines; some are known fallback behavior. Diagnose in that order.

## First: the relevance guard

If a result does not share a distinctive term or a clear synonym with the query,
do not use it. Beta fallback can return popular homepages, shopping pages,
unrelated news, or adult content when upstream engines have nothing.

Treat it as empty, then:

1. Reduce the query to one distinctive noun.
2. Try the matching vertical (`search_news`, `search_images`, `search_videos`,
   `wiki`).
3. Retry once; cold engines can fail transiently.
4. Use another search provider if one is connected.
5. Tell the user Sodeom returned no usable results.

Never cite fallback noise, and never summarize it as if it were relevant.

## Search problems

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Results are unrelated popular pages | Beta fallback when upstream is empty | Apply the relevance guard; simplify or change vertical |
| "No results found" on page 2+ | Fallback only supplied page 1 | Treat page 1 as the end; do not retry page 2 endlessly |
| Same results for different queries | Shared short-lived cache or fallback | Change wording; wait; retry once |
| Results are all from one engine | Other engines failed or were rate-limited | Retry later; try a different query shape |
| Query with `site:` returns noise | Operators are not reliably supported by all upstreams | Use the site's own search, or a provider that supports the operator |
| Brand name returns a different company | Ambiguous query and fallback | Add a distinctive term (product, domain, person) |
| `language` changes to a wrong result set | Upstream language routing is inconsistent | Use the language that matched, or drop the parameter |
| Snippets are empty | Upstream returned titles/URLs only | Fetch the page with `fetch_url` |
| Results include adult content for a benign query | Fallback noise | Treat as empty; add a safe-search qualifier or use another provider |
| Query returns 500 | Upstream search failure | Retry once; if persistent, self-host or use another provider |

### Query patterns that usually work

- Two or three distinctive nouns: `flask sse streaming`
- A domain plus a topic: `flask.palletsprojects.com sessions`
- A version or year when freshness matters: `python 3.13 release notes`
- A quoted exact phrase for a known title: `"The Bridge That Fell for a Song"`
- A Wikipedia-style entity: `Alan Turing` via `wiki`

### Query patterns that often fail

- Long natural-language questions
- Bare brand names with no context
- Rare gibberish with no results
- Heavy operator use (`site:`, `intitle:`, `filetype:`) across engines
- Highly local queries (store hours, local transit) without a location
- Queries that need Google-specific verticals (Maps, Shopping, Flights, Scholar)

## News, images, and videos

| Vertical | Known behavior | Workaround |
| --- | --- | --- |
| **News** | Usually works; broad queries can mix topics | Add a named entity, date, or outlet |
| **Images** | Returns direct image URLs; `link` may be empty | Use `img_src`; verify the host before embedding |
| **Images** | Some hosts block hotlinking or return 403 | Download via your own tool, or link the page |
| **Videos** | Least reliable; can return web results with empty URLs | Search `site:youtube.com <topic>` or use YouTube directly |
| **Videos** | No transcripts or timestamps | Fetch the video page separately; do not invent details |
| **Wiki** | Disambiguation pages and language variants | Add context, or use `search` with the exact title |

Do not claim a video exists because a title appeared in `search_videos` with an
empty URL. Verify the URL first.

## `fetch_url` problems

`fetch_url` is deliberately conservative.

| Message / symptom | Meaning | Fix |
| --- | --- | --- |
| Host not allowlisted | Deployment policy blocks that host | Use the harness fetch tool or a browser |
| Refuses `localhost`, `127.0.0.1`, `10.x`, `192.168.x`, `169.254.x` | SSRF guard | Use local tools for local services |
| 403 from the target | Bot protection or paywall | Open in a browser; do not bypass |
| 404 | Page moved or removed | Search for a new URL |
| Timeout | Slow target or upstream | Retry; try a lighter page |
| Too large / truncated | Fetch or output cap | Lower `max_chars`; fetch a section or use the API |
| Redirect loop | More than 5 hops | Use the final URL directly |
| PDF or binary | Not supported as text | Download and parse with another tool |
| JavaScript-only page | No rendered content | Use a browser automation tool |
| Login required | Private content | Do not attempt to bypass; ask the user |

`fetch_url` accepts only public HTTP(S), validates each redirect hop, fetches at
most 500 KB, and returns at most `max_chars` (default 8000, max 20000). The MCP
result itself is capped at 12,000 characters, so a 20,000-character request may
still be truncated by the transport.

## MCP problems

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| 404 | Used `/apis/mcp` or a trailing path | Use `https://sodeom.com/mcp` |
| 405 on `GET` | Server does not push | Use `POST` JSON-RPC |
| 406 / 415 | Missing or wrong `Content-Type`/`Accept` | `Content-Type: application/json`; `Accept: application/json, text/event-stream` |
| "No tools" after restart | Client cached an old config | Remove and re-add the server; restart fully |
| Tools appear, calls time out | Cold upstream or network | Retry once; simplify the query |
| Session errors | Proxy strips `Mcp-Session-Id` | Forward the header, or use stateless `tools/call` |
| SSE client hangs | Client expects a standalone stream | Use request/response; `GET` is not supported |
| Discovery connects to `sodi.pythonanywhere.com` | Staging host in `/.well-known/mcp.json` | Override with `https://sodeom.com/mcp` |
| Claude Desktop shows nothing | stdio client needs a bridge | Use `npx -y mcp-remote https://sodeom.com/mcp` |
| OpenCode shows nothing | Wrong config shape | Use `mcp.servers.sodeom`, not top-level `mcp.sodeom` |
| Gemini CLI shows nothing | Used `url` instead of `httpUrl` | Use `"httpUrl": "https://sodeom.com/mcp"` |
| Cline shows nothing | Missing `type` | Use `"type": "streamableHttp"` |
| VS Code shows nothing | Used `mcpServers` instead of `servers` | Use `{"servers": {...}}` |

### Verify the endpoint

```bash
curl -i https://sodeom.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

A healthy response is `200` with a JSON-RPC `result.tools` array containing
`search`, `search_news`, `search_images`, `search_videos`, `wiki`, and
`fetch_url`.

### Verify a call

```bash
curl -s https://sodeom.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search","arguments":{"query":"flask","page":1}}}'
```

If this works but your client does not, the bug is in the client config, not the
server.

## REST problems

| Status | Meaning | Fix |
| --- | --- | --- |
| 400 | Missing `q` | Add `?q=...` |
| 404 | Wrong route | Use `/api/search` or `/api/wiki` |
| 500 | Upstream failure | Retry once; use another provider or self-host |
| 503 | Upstream unavailable | Retry later |
| JSON parse error | HTML error page or proxy block | Check status and content type |
| CORS error in browser | Rare; CORS is open | Check the request method and headers |
| Empty `results` with 200 | No direct matches or fallback suppressed | Simplify the query; try another vertical |

```bash
curl -i "https://sodeom.com/api/search?q=flask&page=1"
```

## Browser problems

| Symptom | Fix |
| --- | --- |
| Sodeom opens but query is blank | URL lacks `%s`; use `https://sodeom.com/?q=%s` |
| `%s` appears literally | Browser uses another placeholder; check its docs |
| Add button disabled | Enterprise policy; use a bookmark |
| No "Make default" | Browser build limitation; use the shortcut |
| Firefox keyword ignored | Edit the bookmark; set both URL and keyword |
| Safari will not accept Sodeom | Safari limitation; use a Favorite or Home Screen app |
| Mobile has no custom engine UI | Add to Home Screen instead |

## Discovery and staging host

`https://sodeom.com/.well-known/mcp.json` has referenced
`https://sodi.pythonanywhere.com/mcp` and a staging website. That is a deployment
artifact, not the canonical endpoint. If a client follows discovery:

1. Remove the auto-discovered server.
2. Add a manual remote server with `https://sodeom.com/mcp`.
3. Do not send data to the staging host unless you intend to.

## When to stop debugging Sodeom

Use another provider or self-host when:

- The same query fails repeatedly across verticals.
- The user needs an SLA, quotas, or guaranteed uptime.
- The target requires private-network access.
- The task needs Google-specific surfaces.
- Results are consistently irrelevant for the user's domain.

Say what failed and what you tried. Do not silently invent an answer.

## Diagnostic checklist

- [ ] Query is short and noun-heavy.
- [ ] The right vertical was used.
- [ ] Page 1 was tried before page 2.
- [ ] Results share a term with the query.
- [ ] A page was fetched before it was cited.
- [ ] MCP endpoint is `https://sodeom.com/mcp`.
- [ ] `POST` is used, not `GET`.
- [ ] `Accept` includes `application/json, text/event-stream`.
- [ ] The client config key matches the client.
- [ ] `fetch_url` failure is a policy/SSRF block, not a transient error.
