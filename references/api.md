# Sodeom API reference

Sodeom has two public interfaces over the same index:

| Interface | Endpoint | Best for |
| --- | --- | --- |
| MCP | `https://sodeom.com/mcp` | Agents and MCP clients |
| REST | `https://sodeom.com/api/...` | Shell scripts, curl, web apps |

Both are keyless. There is no signup, no token, no billing, and no documented
rate limit. Be polite anyway: cache results and keep concurrent requests low.

## REST API

Base URL: `https://sodeom.com`

| Endpoint | Returns | Parameters |
| --- | --- | --- |
| `GET /api/search` | JSON results | `q` (required), `page` (1-50), `category` |
| `GET /api/wiki` | JSON wiki results | `q` (required) |
| `GET /placeholder` | Image bytes | `q` (required) |
| `GET /placeholder/url` | Plain-text image URL | `q` (required) |
| `GET /images` | HTML image search page | `q` |
| `GET /videos` | HTML video search page | `q` |
| `GET /news` | HTML news search page | `q` |

`category` accepts `general`, `images`, `videos`, and `news`. It is not listed on
the public `/apis/search` page, but the deployment honors it. Treat it as an
observed feature that may change; the separate HTML routes are stable.

### Search

```bash
curl "https://sodeom.com/api/search?q=flask&page=1"
curl "https://sodeom.com/api/search?q=ai&category=news"
curl "https://sodeom.com/api/search?q=mountain&category=images"
```

Response shape:

```json
{
  "query": "flask",
  "page": 1,
  "category": "general",
  "results": [
    {
      "title": "Flask — web development, one drop at a time",
      "link": "https://flask.palletsprojects.com/",
      "description": "Flask is a lightweight WSGI web application framework...",
      "pretty_url": "flask.palletsprojects.com",
      "engine": "brave"
    }
  ],
  "has_next": true,
  "has_prev": false,
  "total_results": 10,
  "suggestions": [],
  "corrections": [],
  "infoboxes": [],
  "answers": []
}
```

| Field | Meaning |
| --- | --- |
| `query` | Echo of the query |
| `page` | Current page, 1-based |
| `category` | `general`, `images`, `videos`, or `news` |
| `results` | Array of result objects |
| `results[].title` | Page title |
| `results[].link` | Destination URL; may be empty in video/image fallbacks |
| `results[].description` | Snippet |
| `results[].pretty_url` | Display host/path |
| `results[].engine` | Upstream engine that supplied the result |
| `results[].img_src` | Direct image URL for image results, when present |
| `results[].thumbnail_src` | Thumbnail URL, when present |
| `has_next` | Whether another page is advertised |
| `has_prev` | Whether a previous page exists |
| `total_results` | Result count on this page |
| `suggestions` | Related query suggestions |
| `corrections` | Spelling corrections |
| `infoboxes` | Knowledge-panel style data |
| `answers` | Direct answers, when available |

Do not assume every field is present. Image and video results are the most
irregular: `link` can be empty, and `img_src` is the useful field for images.

### Wiki

```bash
curl "https://sodeom.com/api/wiki?q=Alan+Turing"
```

Returns the same envelope with wiki-oriented results and infoboxes. Inspect the
JSON rather than assuming a fixed schema.

### Placeholder images

```bash
# Redirects/serves image bytes
curl -L "https://sodeom.com/placeholder?q=mountain" -o mountain.jpg

# Returns the direct image URL as text
curl "https://sodeom.com/placeholder/url?q=mountain"
```

Use `/placeholder/url` when you only need a URL to embed. Use `/placeholder` when
you want bytes. Public image URLs are often hosted by third parties; check the
host before embedding.

### Errors and behavior

| Status | Meaning | Action |
| --- | --- | --- |
| `200` | Success | Parse JSON |
| `400` | Missing `q` | Add the query parameter |
| `404` | Unknown route | Check the path |
| `500` | Upstream search failure | Retry once, then use another provider |
| `503` | Upstream unavailable | Retry later |

- CORS is open (`Access-Control-Allow-Origin: *`), so browser apps can call it.
- Responses use cache-control headers that discourage storage; do not rely on
  the API as a database.
- There is no documented SLA or rate limit. The instance is a free beta.
- The public site sits behind Cloudflare; connection metadata is visible to
  Cloudflare even though Sodeom says it does not log queries.

## MCP server

Endpoint: `https://sodeom.com/mcp`

| Property | Value |
| --- | --- |
| Transport | Streamable HTTP |
| Protocol | `2025-06-18` preferred; `2025-03-26` and `2024-11-05` accepted |
| Auth | None |
| Methods | `POST` JSON-RPC; `GET` returns 405; `DELETE` ends a session |
| Session header | `Mcp-Session-Id`, optional/stateless |
| Output cap | 12,000 characters per tool result |

### Tools

| Name | Arguments | Notes |
| --- | --- | --- |
| `search` | `query` string, `page` 1-50, `language` string | General web |
| `search_news` | same | Recent news |
| `search_images` | same | Direct image URLs |
| `search_videos` | same | Video results, mostly YouTube |
| `wiki` | `query`, `language` | Wikipedia/Wikidata |
| `fetch_url` | `url`, `max_chars` 500-20000 | Public pages only |

`page` defaults to 1. `max_chars` defaults to 8000. All tools are read-only and
idempotent.

### Initialize

```bash
curl -s https://sodeom.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-06-18",
      "capabilities": {},
      "clientInfo": {"name": "curl", "version": "1.0"}
    }
  }'
```

A successful response contains `result.serverInfo`, `result.capabilities`, and
`result.protocolVersion`. If the server returns `Mcp-Session-Id`, send it on
subsequent calls; if it does not, the calls are stateless.

Optional client notification after initialization:

```json
{"jsonrpc":"2.0","method":"notifications/initialized"}
```

### List tools

```bash
curl -s https://sodeom.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

### Call a tool

```bash
curl -s https://sodeom.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "search",
      "arguments": {"query": "flask sse streaming", "page": 1}
    }
  }'
```

The result shape is standard MCP:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {"type": "text", "text": "1. ...\n   https://..."}
    ],
    "isError": false
  }
}
```

Read every `content` block of type `text`. If `isError` is true, do not treat the
text as search results; report the error or retry with a simpler query.

### Batch requests

JSON-RPC batches are accepted:

```bash
curl -s https://sodeom.com/mcp \
  -H 'Content-Type: application/json' \
  -d '[
    {"jsonrpc":"2.0","id":1,"method":"tools/list"},
    {"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"wiki","arguments":{"query":"Alan Turing"}}}
  ]'
```

Keep batches small. A single slow tool can hold up the whole batch.

### `fetch_url` safety

`fetch_url` is the only tool that touches an arbitrary URL. Its guardrails:

- Only `http` and `https`.
- Rejects localhost, private, loopback, link-local, and other non-public IPs.
- Follows redirects manually, maximum 5, validating each hop.
- Fetches at most 500 KB.
- Returns at most `max_chars` characters (default 8000, max 20000).
- Some deployments enforce a host allowlist. If a host is blocked, that is a
  deployment policy, not a transient error.

Use the harness's own fetch or a browser when a host is blocked. Never paste
cookies, auth headers, or private URLs into the tool.

### Event-stream responses

Some clients send `Accept: text/event-stream`. In that case the response body is
SSE-framed:

```
event: message
data: {"jsonrpc":"2.0","id":3,"result":{...}}
```

Read the `data:` line and parse it as JSON. `GET /mcp` returning 405 is expected;
the server does not provide a standalone event stream.

### Rate, cache, and reliability

- No documented rate limit. Keep it under a few requests per second and cache.
- Shared cache entries are short-lived. Repeated identical queries may return
  stale results.
- Beta fallback can return unrelated popular pages when upstreams are empty.
  Apply the relevance guard in `SKILL.md` before citing anything.
- Video search is the least reliable vertical. Image search returns direct image
  URLs but often lacks a page URL.
- Page 2+ often has no results when the fallback supplied page 1. Treat an empty
  page 2 as "end of results", not as a failure.

## Minimal Python client

```python
import json
import urllib.parse
import urllib.request

BASE = "https://sodeom.com"


def search(query: str, page: int = 1, category: str = "general") -> dict:
    params = urllib.parse.urlencode(
        {"q": query, "page": page, "category": category}
    )
    request = urllib.request.Request(
        f"{BASE}/api/search?{params}",
        headers={"User-Agent": "sodeom-skill/1.0"},
    )
    with urllib.request.urlopen(request, timeout=30) as response:
        return json.load(response)


data = search("flask sse streaming")
for result in data.get("results", []):
    print(result.get("title"), result.get("link"))
```

For MCP from Python, use the official SDK as shown in
[`mcp-clients.md`](mcp-clients.md#python-sdk).
