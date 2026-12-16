# HatFetch - agent notes

## What it is
`hatfetch` (npm) is a stdio MCP server with three tools: `scrape`, `crawl`, `screenshot`. It returns pages as clean Markdown and gets past IP/anti-bot blocks through ProxyHat residential proxies. The fetching engine (HTTP, browser escalation, block detection, proxy resolution) lives in the separate [`hatbreak`](https://github.com/ProxyHatCom/hatbreak) package; this repo is only the MCP wrapper (`src/index.ts`, `src/tools/`). Fix fetch behaviour in hatbreak, not here.

For account management (balance, sub-users, locations, proxy URLs, one-call proxy tests, ISP proxies, plans and payments) the hosted ProxyHat MCP `https://api.proxyhat.com/mcp` (docs `https://docs.proxyhat.com/mcp`) is the right tool; HatFetch does not do that.

## Commands
Run Node through docker, not on the host:

```bash
docker run --rm -v "$PWD":/w -w /w --user 1000 -e HOME=/tmp node:22 npm ci
docker run --rm -v "$PWD":/w -w /w --user 1000 -e HOME=/tmp node:22 npm run typecheck
docker run --rm -v "$PWD":/w -w /w --user 1000 -e HOME=/tmp node:22 npm test
docker run --rm -v "$PWD":/w -w /w --user 1000 -e HOME=/tmp node:22 npm run build
```

## Environment variables
All config is env vars, read by hatbreak:

| Variable | Meaning |
|---|---|
| `PROXYHAT_API_KEY` | Account API key; auto-selects an active sub-user. Optional: without any proxy config the fetch is direct. |
| `PROXYHAT_USERNAME` / `PROXYHAT_PASSWORD` | A sub-user's gateway login (alternative to the key). |
| `PROXYHAT_SUBUSER` | Pin a sub-user by name or UUID (with the key). |
| `PROXYHAT_COUNTRY` / `PROXYHAT_REGION` / `PROXYHAT_CITY` | Geo targeting. A city needs a region, and a region needs a country (e.g. `us` / `new_york` / `new_york_city`). |
| `PROXYHAT_STICKY` | Keep one IP for a TTL, e.g. `30m`. |
| `PROXYHAT_FILTER` | IP quality tier: `medium` (default), `high`, `high-speed-fast`, `medium-speed-fast`, `none`. |
| `PROXY_URL` | Any `http(s)://user:pass@host:port` proxy instead of ProxyHat. |

## Traps
- A sub-user with `traffic_limit` 0 has NO traffic (not unlimited). hatbreak skips it; "no usable sub-user" usually means every sub-user is suspended, provisioning or out of traffic.
- Traffic is integer bytes, 1 GB = 10^9.
- Never log or print the API key or proxy password; MCP clients put them in plain config files, so docs should show placeholders only.
- stdout is the MCP protocol channel. Never `console.log` in server code; use stderr.
- Browser mode downloads Chromium (~150 MB) on first use.
- The registry `server.json` and `package.json` `mcpName`/version must match each release; npm publishing is currently gated, do not tag or release without the owner.
- `docs/superpowers` is internal planning noise, not user documentation.
- README client snippets: the MCP clients change their config formats often; re-check against each client's official docs when editing them.
