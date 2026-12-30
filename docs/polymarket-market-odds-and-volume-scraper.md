# Polymarket Market Odds & Volume Scraper: free n8n workflow

A free n8n workflow that runs the [Polymarket Market Odds & Volume Scraper](https://apify.com/crawlyth-forge/polymarket-market-odds-and-volume-scraper) Apify Actor and returns `question`, `eventTitle`, `category`, `outcomePrices`, `bestBid` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Polymarket market odds scraper
- Platform: Polymarket
- Workflow file: [workflows/polymarket-market-odds-and-volume-scraper.json](../workflows/polymarket-market-odds-and-volume-scraper.json) (import link: `https://scraperfinder.com/n8n/polymarket-market-odds-and-volume-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/polymarket-market-odds-and-volume-scraper/
- Actor: https://apify.com/crawlyth-forge/polymarket-market-odds-and-volume-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/polymarket-market-odds-and-volume-scraper/

## What it does

Collect Polymarket prediction markets by keyword, event, category, condition ID or market URL, or browse trending and recently resolved markets. Each record carries outcome prices, best bid/ask, spread, volume windows, liquidity, event metadata and UMA resolution status, with no login or proxy.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | trending | How to find markets. Search by keyword, browse the highest-volume markets, open one event, look up exact IDs, open market/event URLs, or list recently resolved markets. |
| `query` | string | no |  | Keyword for mode=search, or an event name for mode=byEvent. Examples: bitcoin, federal reserve, champions league. |
| `conditionId` | string | no |  | One Polymarket condition ID (0x...) for mode=byConditionId. Read it from any market record or the Polymarket URL. |
| `conditionIds` | array | no |  | Several condition IDs at once for mode=byConditionId. Each is fetched in batches of 20. |
| `eventSlugs` | array | no |  | Polymarket event slugs (the last part of polymarket.com/event/...) for mode=byEvent or mode=bySlug. |
| `marketSlugs` | array | no |  | Polymarket market slugs for mode=bySlug. Full URLs are also accepted. |
| `startUrls` | array | no |  | Full market or event URLs for mode=bySlug, e.g. `https://polymarket.com/event/fed-decision-in-december.` |
| `category` | string | no | all | Filter discovery by Polymarket's top-level category tag. The tag is applied server-side before pagination. |
| `minVolume` | number | no |  | Drop markets whose all-time traded volume is below this amount. |
| `minVolume24hr` | number | no |  | Drop markets that traded less than this in the last 24 hours. Useful for finding live markets only. |
| `minLiquidity` | number | no |  | Drop markets with less than this much liquidity available. |
| `resolvedOnly` | boolean | no | false | Keep only markets with a final UMA resolution. In mode=resolved this is on by default. |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "maxPages": 1,
  "mode": "trending"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `question` | Question |
| `eventTitle` | Event Title |
| `category` | Category |
| `outcomePrices` | Outcome Prices |
| `bestBid` | Best Bid |
| `bestAsk` | Best Ask |
| `spread` | Spread |
| `volume` | Volume |
| `volume24hr` | Volume24hr |
| `volume1wk` | Volume1wk |
| `liquidity` | Liquidity |
| `endDate` | End Date |
| `resolved` | Resolved |
| `winningOutcome` | Winning Outcome |
| `url` | Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/polymarket-market-odds-and-volume-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
