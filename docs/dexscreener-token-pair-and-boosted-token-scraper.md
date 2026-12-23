# DexScreener, GeckoTerminal & Birdeye DEX Token Tracker: free n8n workflow

A free n8n workflow that runs the [DexScreener, GeckoTerminal & Birdeye DEX Token Tracker](https://apify.com/dataspryva/dexscreener-token-pair-and-boosted-token-scraper) Apify Actor and returns `pairAddress`, `tokenSymbol`, `quoteTokenSymbol`, `priceUsd`, `liquidity` and more as clean, deduped rows for Google Sheets or your next node.

- Job: DexScreener, GeckoTerminal
- Platform: DexScreener
- Workflow file: [workflows/dexscreener-token-pair-and-boosted-token-scraper.json](../workflows/dexscreener-token-pair-and-boosted-token-scraper.json) (import link: `https://scraperfinder.com/n8n/dexscreener-token-pair-and-boosted-token-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/dexscreener-token-pair-and-boosted-token-scraper/
- Actor: https://apify.com/dataspryva/dexscreener-token-pair-and-boosted-token-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/dexscreener-token-pair-and-boosted-token-scraper/

## Watch the Short

- [Put token pair data in one sheet](https://www.youtube.com/shorts/ZnW67ncXJLQ)

## What it does

Track DEX tokens, pools and markets from DexScreener, GeckoTerminal, Birdeye, Raydium, Orca, Zora, CoinGecko, Jupiter and DefiLlama across 50+ chains. Get prices, liquidity, volume, transactions, APR, TVL, OHLCV candles, boosted and trending tokens, new listings and DEX analytics.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Mode of the selected source. Each mode uses its own fields below. DexScreener, GeckoTerminal, Birdeye, Raydium, Orca, Zora, CoinGecko, Jupiter and DefiLlama modes are supported. |
| `source` | string | no | dexscreener | Which DEX data source to query. Keep DexScreener for the original DexScreener modes, or pick another source/API. 'auto' detects the source from pasted URLs. |
| `queries` | array | no |  | Token names, symbols, pair text such as SOL/USDC, token addresses, or DexScreener URLs. Multiple queries fan out. (mode=search) |
| `tokenAddresses` | string | no |  | One or more token contract addresses or DexScreener token URLs, separated by commas or new lines. (mode=byToken, orders) |
| `pairAddresses` | array | no |  | Pair URLs, chain:pairAddress, or bare pair addresses. Bare addresses need a specific chain. (mode=byPair) |
| `poolAddress` | string | no |  | Pool/pair address for GeckoTerminal poolDetails (or a fallback for pair lookup). Required with a specific chainId for poolDetails. |
| `chainId` | string | no | all | Blockchain to read. Required for byToken when not 'all', for bare pair addresses, and for orders. Also filters search and promotion feeds locally. |
| `customChainId` | string | no |  | Optional override for a chain added after this release, e.g. 'newchain'. When set it replaces Chain. |
| `feed` | string | no | boostedTop | Which live promotion feed to read. (mode=discovery) |
| `metaSlugs` | array | no |  | Narrative slugs such as ai, dog, cat, or x402. Run mode=metas to discover live slugs. (mode=metaPairs) |
| `newListingType` | string | no | All | Birdeye newListings filter: All, Liquidity or PriceIncrease. |
| `timeFrame` | string | no | 24h | Birdeye topMarket window: 24h or 7d. |

33 more optional fields on the Actor's Input tab.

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

Columns from the Actor's dataset schema, build 1.1.1:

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
| `source` | Source |
| `pairUrl` | Pair Url |

The full dataset has 8 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/dexscreener-token-pair-and-boosted-token-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
