# Self-host Sodeom

The public instance at `https://sodeom.com` is free, but self-hosting gives you
control over uptime, logs, rate limits, and network path. Sodeom is a Flask app
with a vendored SearXNG instance. The source is GPLv3.

> Self-hosting does not make you anonymous. Your server still sends queries to
> upstream engines such as Brave, Bing, DuckDuckGo, Wikipedia, and YouTube, and
> those providers see the request from your server's IP. Sodeom removes the
> account and profile layer; it is not a VPN.

## Requirements

- Python 3.10 or newer
- Git
- A Linux host (tested on Linux; macOS should work for development)
- Ports 9999, 8888, and optionally 8080 free
- Enough RAM for SearXNG plus Flask (a small VPS is usually enough)
- A domain and TLS certificate for any public deployment

## Local quick start

```bash
git clone https://github.com/sodeom/sodeom.git
cd sodeom
bash start.sh
```

`start.sh` creates/uses the virtual environment, starts the vendored SearXNG,
starts the Flask app, and wires the proxy relay. The first boot is slower because
SearXNG has to initialize.

Open:

```
http://127.0.0.1:9999
```

If the environment is already prepared, the documented direct start is:

```bash
.venv/bin/python app.py
```

Default ports:

| Service | Port |
| --- | --- |
| Flask app | 9999 |
| SearXNG | 8888 |
| Proxy relay | 8080 |

Logs:

```
/tmp/searxng.log
/tmp/proxy.log
```

Stop the stack with `Ctrl+C` in the terminal running `start.sh`, or kill the
processes it started. Check for orphaned SearXNG processes if a restart fails.

## Docker and Gunicorn

The repository includes Docker and Gunicorn support. Use the files in the repo
rather than a generic command, because the paths, ports, and entrypoints are
pinned there.

- Build from the repo's `Dockerfile` if present.
- Use the repo's Gunicorn config or Docker entrypoint.
- Do not expose SearXNG (8888) or the proxy (8080) directly to the internet.
- Put TLS and a rate limit in front of the Flask app.

A production shape:

```
Internet -> TLS reverse proxy -> Flask/Gunicorn :9999 -> SearXNG :8888
                                                \-> proxy relay :8080
```

Only the reverse proxy should be public. Bind the app to `127.0.0.1` if the proxy
runs on the same host.

## Environment variables

The repo documents these. Names can change; check the current README and
`docker-compose`/Dockerfile before deploying.

| Variable | Purpose |
| --- | --- |
| `FLASK_SECRET_KEY` | Flask session/signing secret. Set a long random value. |
| `SEARXNG_URL` | URL of the SearXNG instance, default local `8888`. |
| `SEARXNG_DISABLE_LOCAL_START` | Set to `1` when using an external SearXNG. |
| `PROXY_WORKER_URL` | URL of the Bing RSS → Brave relay worker. Optional fallback. |
| `USER_DB_PATH` | Path for the local user database, if enabled. |
| AI provider keys | Optional; only needed for `/ai`, `/ai/agent`, and `/v1` endpoints. |

Generate a secret:

```bash
python3 -c 'import secrets; print(secrets.token_hex(32))'
```

Put it in the environment or a local `.env` file that is never committed. Do not
reuse the example value.

## The proxy relay

Sodeom's fallback chain uses a small Cloudflare Worker to turn Bing RSS results
into a Brave SERP-style response. The public instance uses one. For self-hosting:

- If you do not need the fallback, leave `PROXY_WORKER_URL` unset and rely on
  SearXNG's direct engines.
- If you want the fallback, deploy the worker from the repo and set
  `PROXY_WORKER_URL` to its URL.
- Keep the worker private or rate-limited; it is an upstream proxy, not a public
  API.

## Tests

The repo documents a smoke test:

```bash
python -m unittest test_everything.SodeomSmokeTest
```

Run it after setup. It may touch upstream engines and can be slow. For a release,
also check:

- `/` loads
- `/api/search?q=flask` returns JSON
- `/api/wiki?q=Alan+Turing` returns JSON
- `/mcp` accepts a JSON-RPC `tools/list` POST
- `fetch_url` refuses `http://127.0.0.1` and `http://169.254.169.254`
- A blocked/unknown host fails closed

## Production checklist

- [ ] Set a strong `FLASK_SECRET_KEY`; never commit it.
- [ ] Run behind TLS (Caddy, Nginx, Traefik, or a cloud load balancer).
- [ ] Expose only the reverse proxy; firewall 8888 and 8080.
- [ ] Add rate limiting at the proxy (per IP and per route).
- [ ] Set request size limits and timeouts.
- [ ] Disable Flask debug mode.
- [ ] Pin dependencies and rebuild on security updates.
- [ ] Monitor disk, memory, and upstream error rates.
- [ ] Rotate/retain logs according to your policy; Sodeom's default is minimal.
- [ ] Back up any local database (`USER_DB_PATH`) if you enable it.
- [ ] Test SSRF protection from the host, not just from a browser.
- [ ] Publish a privacy policy and contact address.
- [ ] Respect upstream engine terms and rate limits.
- [ ] Keep the GPLv3 source available for any distributed modifications.

## Scaling notes

- SearXNG is the bottleneck on cold queries; caching helps.
- Run multiple Gunicorn workers, but keep upstream concurrency modest.
- Use a shared cache if you run multiple app instances.
- Do not put a CDN in front of `/mcp` or `/api` without understanding how it
  handles POST bodies and streaming responses.
- The MCP server is stateless enough to sit behind a normal HTTP load balancer,
  but sticky sessions are safer if you rely on `Mcp-Session-Id`.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Port 9999 in use | Old process still running | `ss -ltnp | grep 9999`, stop it, restart |
| SearXNG never becomes ready | First boot or missing dependency | Check `/tmp/searxng.log`; wait, then restart |
| Empty results everywhere | Upstream engines blocked/rate-limited | Check `/tmp/proxy.log`; try a simpler query; check network egress |
| `fetch_url` blocks everything | Egress firewall or allowlist | Allow public HTTP(S) outbound; check the deployment config |
| MCP 404 | Wrong path | The endpoint is `/mcp`, not `/apis/mcp` |
| MCP 405 on GET | Expected | Use POST JSON-RPC |
| Sessions drop behind a proxy | Proxy strips `Mcp-Session-Id` | Forward the header or use stateless calls |
| Docker build fails | Missing build context or env | Read the repo Dockerfile; build from the repo root |

## License

Sodeom is GPLv3. If you run a modified version as a network service, review the
GPL and your obligations. The MCP integration guide is MIT. This skill's content
is MIT.
