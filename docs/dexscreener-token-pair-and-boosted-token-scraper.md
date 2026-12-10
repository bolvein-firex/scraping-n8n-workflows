# DexScreener Token Pair & Boosted Token Scraper: free n8n workflow

A free n8n workflow that runs the [DexScreener Token Pair & Boosted Token Scraper](https://apify.com/dataspryva/dexscreener-token-pair-and-boosted-token-scraper) Apify Actor and returns `pairAddress`, `tokenSymbol`, `quoteTokenSymbol`, `priceUsd`, `liquidity` and more as clean, deduped rows for Google Sheets or your next node.

- Job: DexScreener token pair scraper
- Platform: DexScreener
- Workflow file: [workflows/dexscreener-token-pair-and-boosted-token-scraper.json](../workflows/dexscreener-token-pair-and-boosted-token-scraper.json) (import link: `https://scraperfinder.com/n8n/dexscreener-token-pair-and-boosted-token-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/dexscreener-token-pair-and-boosted-token-scraper/
- Actor: https://apify.com/dataspryva/dexscreener-token-pair-and-boosted-token-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/dexscreener-token-pair-and-boosted-token-scraper/

## Watch the Short

- [Put token pair data in one sheet](https://www.youtube.com/shorts/ZnW67ncXJLQ)

## What it does

Look up decentralized exchange trading pairs by token or pair address, search tokens by name or symbol, or pull the latest boosted tokens and token profiles across 20 blockchains. Returns price, liquidity, volume, and transaction counts.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect. Each mode uses its own fields below. |
| `queries` | array | no |  | Token names, symbols, pair text such as SOL/USDC, token addresses, or DexScreener URLs. Multiple queries fan out. (mode=search) |
| `tokenAddresses` | string | no |  | One or more token contract addresses or DexScreener token URLs, separated by commas or new lines. (mode=byToken, orders) |
| `pairAddresses` | array | no |  | Pair URLs, chain:pairAddress, or bare pair addresses. Bare addresses need a specific chain. (mode=byPair) |
| `chainId` | string | no | all | Blockchain to read. Required for byToken when not 'all', for bare pair addresses, and for orders. Also filters search and promotion feeds locally. |
| `customChainId` | string | no |  | Optional override for a chain added after this release, e.g. 'newchain'. When set it replaces Chain. |
| `feed` | string | no | boostedTop | Which live promotion feed to read. (mode=discovery) |
| `metaSlugs` | array | no |  | Narrative slugs such as ai, dog, cat, or x402. Run mode=metas to discover live slugs. (mode=metaPairs) |
| `allPools` | boolean | no | false | When on, byToken returns every pool of each token on the chain. When off, it returns the best pair per token. |
| `minLiquidityUsd` | number | no |  | Skip pairs with liquidity below this USD value. |
| `maxLiquidityUsd` | number | no |  | Skip pairs with liquidity above this USD value. |
| `minVolume24hUsd` | number | no |  | Skip pairs with 24-hour volume below this USD value. |

24 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "queries": [
    "USDC"
  ],
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `chainId` | Chain Id |
| `dexId` | Dex Id |
| `pairAddress` | Pair Address |
| `tokenSymbol` | Token Symbol |
| `quoteTokenSymbol` | Quote Token Symbol |
| `priceUsd` | Price Usd |
| `liquidity` | Liquidity |
| `volume` | Volume |
| `marketCap` | Market Cap |
| `info` | Info |
| `flags` | Flags |
| `pairUrl` | Pair Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/dexscreener-token-pair-and-boosted-token-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
