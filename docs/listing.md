# X-RAY listing texts

One text for every MCP, x402 and agent catalog, in the words a person asks an assistant. Checked on 1 January 2027: 3,455 organisations on x-ray.me (written as "about 3,500"), MCP server 1.7.0, MCP Registry entry `me.x-ray/mcp`. Name no count of tools: it changes.

## Card

| Field | Value |
|---|---|
| Name | X-RAY |
| Server URL | `https://mcp.x-ray.me` (Streamable HTTP, OAuth with dynamic client registration and PKCE, no API keys) |
| Registry name | `me.x-ray/mcp` |
| In assistants | ChatGPT: https://chatgpt.com/plugins/plugin_asdk_app_6b22569e859c81918cbcdc16e173147f · Claude: https://claude.ai/directory/connectors/x-ray |
| Pay per call | x402 v2, USDC on Base or Solana, no account: `https://mcp.x-ray.me/x402/{tool}?{args}`; discovery at `https://mcp.x-ray.me/.well-known/x402` and `https://mcp.x-ray.me/openapi.json`; live prices at `https://mcp.x-ray.me/x402/_prices` |
| Website | https://x-ray.me |
| Docs | connect any client: https://x-ray.me/docs/connect · what the tools answer: https://x-ray.me/docs/mcp-capabilities · pay per call: https://x-ray.me/docs/pay-per-call · for an agent that sets itself up: https://x-ray.me/get-started.md |
| Pricing | https://x-ray.me/pricing |
| Privacy, terms | https://x-ray.me/privacy · https://x-ray.me/terms |
| Support | hello@x-ray.me |
| Icon | https://x-ray.me/icon-512.png (512×512) · https://x-ray.me/icon-256.png |
| Repository | https://github.com/xrayme1337/x-ray-agent-kit (client configs, Claude plugin, Gemini extension, skill, x402 client) |
| Categories | Data and analytics · Finance and research · Crypto |
| Tags | crypto, web3, defi, blockchain, exchange, token, regulation, sanctions, licence, governance, treasury, due-diligence, market-intelligence, x402, read-only |

## One-liner (192 characters)

Crypto and Web3 research for your assistant: who controls a protocol or token, whether an exchange is licensed or sanctioned, where a project's money sits and what changed in crypto this week.

## Short line (95 characters, for lists with a 100 or 120 limit)

Crypto research: who controls a protocol, who is licensed or sanctioned, what changed this week

## Description

X-RAY answers questions about crypto and Web3 companies, protocols, exchanges, funds, DAOs and blockchains from public sources, and names the source of every fact.

Ask it:

- Who owns or controls Uniswap? Who can upgrade this token's contract, and with what delay?
- Is Binance (or Kraken, Upbit, bitFlyer) licensed under MiCA in the EU, registered in Korea or Japan, or on OFAC's sanctions list?
- Is this crypto address on OFAC's list?
- What does Lido's treasury hold, and where does Aave's liquidity sit?
- What happened in crypto this week: the biggest moves in market cap and TVL, licences, sanctions, hacks, funding rounds and listings?
- Compare Aave with Compound, or Solana with Base.
- List the MiCA-licensed crypto service providers in Germany, or the DeFi exploits of the last year.
- Which token unlocks and DAO votes are coming up?

It reads regulators' registers (ESMA MiCA, OFAC, SEC, Japan FSA, Korea FIU, UK Companies House), the chains themselves (admin keys, multisigs, governance, treasuries) and market data (DefiLlama, CoinMarketCap, L2BEAT and more) for about 3,500 organisations. A value no source states is answered as not read, never as zero.

All tools are read-only. X-RAY moves no funds, holds no keys and gives no price forecasts or trading advice. A new account gets full answers for its first week.

(Leave the last sentence out where a catalog allows no trial wording, as ChatGPT's does.)

## Example prompts

1. Who controls Uniswap, and who can upgrade its token?
2. Is Binance licensed under MiCA in the EU?
3. What happened in crypto this week?
4. Compare Aave and Compound.
5. List the MiCA-licensed crypto service providers in Germany.

## Pricing (for forms)

Reading x-ray.me is free. For an assistant: full answers free for a new account's first week, then previews; search by name, what changed this week and a player's regulatory status stay free and whole. Pro $199 a month: 1 seat, 5,000 MCP calls a month. Team $990 a month: 5 seats, 30,000 pooled MCP calls. Enterprise from $3,000 a month on an annual contract: 10 seats or more, no monthly call limit. Annual plans of Pro and Team include two months free. Pay per call over x402 without an account: $0.005 or $0.01 a call, the search by name free.

## Entries for GitHub lists

awesome-remote-mcp-servers (the description must stay under 120 characters):

```markdown
- [X-RAY](https://x-ray.me/?utm_source=awesome-remote&utm_medium=listing) `https://mcp.x-ray.me`
  🔐 - Crypto research: who controls a protocol, who is licensed or sanctioned, what changed this week
```

Web3 and x402 lists (one line):

```markdown
- [X-RAY](https://x-ray.me) - Crypto and Web3 research with the source of every fact: who controls a protocol or token, whether an exchange is licensed or sanctioned, where a project's money sits and what changed this week. Remote MCP server (`https://mcp.x-ray.me`, OAuth) and x402 pay-per-call lane (USDC on Base and Solana).
```

Every link in a listing gets a UTM tag: `?utm_source=<catalog>&utm_medium=listing`.
