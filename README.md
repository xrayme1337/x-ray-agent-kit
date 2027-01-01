# X-RAY for agents

[X-RAY](https://x-ray.me) answers questions about crypto and Web3 companies, protocols, exchanges, funds, DAOs and blockchains from public sources, and names the source of every fact: who controls a protocol or a token, whether an exchange is licensed or sanctioned, where a project's money sits, who it is tied to and what changed in crypto this week.

It reads regulators' registers (ESMA's MiCA file, OFAC, SEC, Japan FSA, Korea FIU, UK Companies House), the chains themselves (admin keys, multisigs, governance, treasuries) and market data (DefiLlama, CoinMarketCap, L2BEAT and more) for about 3,500 organisations. What no source states is answered as not read, never as zero.

This repository holds everything an agent platform needs to connect to the X-RAY MCP server, listed in the official MCP Registry as `me.x-ray/mcp`:

| Path | What it is |
|---|---|
| `.mcp.json` | MCP server config (`https://mcp.x-ray.me`, Streamable HTTP, OAuth) |
| `.claude-plugin/` | Claude Code plugin manifest and marketplace file |
| `skills/x-ray/SKILL.md` | Agent skill with recipes: what changed this week, who controls a player, due diligence, a check of an address or a licence, a register in full, comparison, the state of a chain or a sector |
| `gemini-extension.json`, `GEMINI.md` | Gemini CLI extension |
| `registry/server.json` | Entry for the official MCP Registry |
| `examples/x402-client/` | Pay-per-call client (x402 v2, USDC on Base and Solana) |
| `docs/listing.md` | Listing texts for catalogs |

All tools are read-only. X-RAY holds no funds, executes no trades, signs no transactions, and gives no price forecast and no trading or investment advice.

## Connect

Server URL for every client: **`https://mcp.x-ray.me`**. Sign-in is OAuth with an e-mail and a code; no API keys.

**ChatGPT:** open [X-RAY's page in the plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b22569e859c81918cbcdc16e173147f), press Install plugin, then Connect.

**Claude (web and desktop):** open [X-RAY's page in the connector directory](https://claude.ai/directory/connectors/x-ray) and press Connect. By its address: Customize → Connectors → Add custom connector → paste the URL.

**Claude Code:**
```bash
claude mcp add --transport http x-ray https://mcp.x-ray.me
```
or install the plugin with its skill:
```
/plugin marketplace add xrayme1337/x-ray-agent-kit
/plugin install x-ray@x-ray
```

**Cursor:** [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=x-ray&config=eyJ1cmwiOiJodHRwczovL21jcC54LXJheS5tZSJ9) or add to `mcp.json`:
```json
{ "mcpServers": { "x-ray": { "url": "https://mcp.x-ray.me" } } }
```

**VS Code:** [Install in VS Code](vscode:mcp/install?%7B%22name%22%3A%22x-ray%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.x-ray.me%22%7D) or add to `.vscode/mcp.json`:
```json
{ "servers": { "x-ray": { "type": "http", "url": "https://mcp.x-ray.me" } } }
```

**Windsurf** (`mcp_config.json`):
```json
{ "mcpServers": { "x-ray": { "serverUrl": "https://mcp.x-ray.me" } } }
```

**Codex** (`config.toml`):
```toml
[mcp_servers.x-ray]
url = "https://mcp.x-ray.me"
```

**Gemini CLI:**
```bash
gemini extensions install https://github.com/xrayme1337/x-ray-agent-kit
```

**Agent skill only** (any agent that reads `skills/*/SKILL.md`):
```bash
npx skills add xrayme1337/x-ray-agent-kit
```

Gemini's app, Perplexity, Grok, Le Chat and any other MCP client: the steps are at https://x-ray.me/docs/connect. An agent that sets itself up can read https://x-ray.me/get-started.md.

## Access

- **Without an account**, `search_entities`, `get_turn` and `get_actor_status` answer in Claude, Claude Code and ChatGPT. The other tools ask for X-RAY's sign-in the first time.
- **With a free account**, every tool answers in full for the first week. After it the answers are previews: lists cut to 3 rows, numbers held back, `paywalled: true`. The three tools above stay whole.
- **With a plan**, every answer is full: https://x-ray.me/pricing.
- **Agents that pay per call** need no account: the same tools under the same names at `https://mcp.x-ray.me/x402/{tool}?{args}`, paid in USDC on Base or Solana over [x402](https://x402.org). The first request answers `402` with the price, the client pays and asks again. `search_entities` costs nothing there, so an agent can check that X-RAY knows a player before it pays. Live prices: https://mcp.x-ray.me/x402/_prices. Discovery: `https://mcp.x-ray.me/.well-known/x402` and `https://mcp.x-ray.me/openapi.json`. The first paid call step by step: https://x-ray.me/docs/x402-first-call; a ready client for both networks: [`examples/x402-client/`](examples/x402-client/).

## Tools

Every tool is read-only and says so (`readOnlyHint`):

- This week: `get_turn`, `get_radar`, `get_board`, `get_calendar`
- One player: `get_due_diligence` (the whole check in one answer), `get_actor`, `get_actor_control`, `get_actor_capital`, `get_actor_status`, `get_actor_relations`, `get_actor_moves`, `get_venue_listings`, `get_company_events`, `get_company_metrics`
- Registers and checks: `get_register` (the lists regulators, registries and contracts keep, in full), `check_license` (a company in the registers of the EU, Korea and Japan), `check_address` (OFAC's list and, for a token contract, who can change its code)
- Players and scopes: `search_entities`, `list_actors`, `compare`, `list_recent_events`, `get_scope`, `get_scope_metrics`, `list_scopes`
- Landscape: `get_landscape`, `get_landscape_brief`, `list_landscape_events`, `list_narratives`, `get_narrative`
- Hiring: `search_vacancies`, `get_vacancy`, `hiring_stats`, `salary_stats`

Every answer carries `source`, the X-RAY page with the same data. An unknown name is answered as not found with the closest names, and a renamed player's old slug answers as the player that holds it now. What each tool takes and returns: https://x-ray.me/docs/mcp-capabilities.

## Links

Site https://x-ray.me · Docs https://x-ray.me/docs · Connect https://x-ray.me/docs/connect · Pay per call https://x-ray.me/docs/pay-per-call · Pricing https://x-ray.me/pricing · Support hello@x-ray.me

First built at the Colosseum Crypto World's Fair hackathon, October 2026. MIT License.
