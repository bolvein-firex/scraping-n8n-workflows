# StockX & GOAT Sneaker Prices, Sales & Release Dates: free n8n workflow

A free n8n workflow that runs the [StockX & GOAT Sneaker Prices, Sales & Release Dates](https://apify.com/xyrelith-data/stockx-market-price-and-sales-history-finder) Apify Actor and returns `source`, `siteName`, `lowestAskPrice`, `price`, `retailPrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: StockX & GOAT sneaker prices, sales & release dates
- Platform: StockX
- Workflow file: [workflows/stockx-and-goat-sneaker-prices-sales-and-release-dates.json](../workflows/stockx-and-goat-sneaker-prices-sales-and-release-dates.json) (import link: `https://scraperfinder.com/n8n/stockx-and-goat-sneaker-prices-sales-and-release-dates.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/stockx-and-goat-sneaker-prices-sales-and-release-dates/
- Actor: https://apify.com/xyrelith-data/stockx-market-price-and-sales-history-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/stockx-and-goat-sneaker-prices-sales-and-release-dates/

## What it does

Collect sneaker and streetwear market data from StockX, GOAT and Stadium Goods: lowest asks, highest bids, per-size prices, sales history and trending items, plus SneakerFiles and Nice Kicks release dates, style codes, colorways and retail prices.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect. Search, brand, category, product, URL, trending and release-calendar modes work across sources; salesHistory is StockX-only. |
| `source` | string | no | stockx | Marketplace or release calendar to read: StockX, GOAT, Stadium Goods, SneakerFiles or Nice Kicks. |
| `searchQueries` | array | no | ["jordan"] | One or more keywords for mode=search, e.g. 'jordan 4 retro', 'yeezy 350', 'rolex submariner'. |
| `productSlugs` | array | no | [] | Products for mode=byProduct or mode=salesHistory. Paste a StockX, GOAT or Stadium Goods product URL or the slug/handle after the product path. |
| `startUrls` | array | no | [] | Search, category, brand, browse, collection, release-calendar or product URLs for mode=byUrl. |
| `brand` | string | no |  | Brand alias for mode=byBrand, e.g. 'jordan', 'nike', 'new-balance', 'casio'. When set in other marketplace modes it narrows results to that brand. |
| `category` | string | no |  | Category for mode=byCategory or to narrow marketplace results. GOAT supports sneakers, apparel, accessories, watches and collectibles; Stadium Goods supports sneakers, apparel… |
| `gender` | string | no |  | Optional audience filter for StockX and GOAT search/brand/category modes; Stadium Goods matches audience tags where present. |
| `color` | string | no |  | Optional color filter for StockX and GOAT search/brand/category modes; release calendars match colorways where published. |
| `sortBy` | string | no | featured | Order of results: StockX sorts, GOAT sorts, or price/date sorting on other sources. |
| `condition` | string | no |  | Optional condition filter for GOAT marketplace records. |
| `releaseBrand` | string | no | all | Only include releases from this brand on SneakerFiles or Nice Kicks. 'all' includes every brand. |

15 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "includeProductDetails": false,
  "includeVariants": false,
  "maxItems": 25,
  "maxPages": 1,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `siteName` | Site Name |
| `title` | Title |
| `name` | Name |
| `brand` | Brand |
| `category` | Category |
| `sku` | Sku |
| `lowestAsk` | Lowest Ask |
| `lowestAskPrice` | Lowest Ask Price |
| `highestBid` | Highest Bid |
| `lastSale` | Last Sale |
| `salesLast72Hours` | Sales Last72 Hours |
| `price` | Price |
| `retailPrice` | Retail Price |
| `releaseDate` | Release Date |
| `styleCode` | Style Code |
| `colorway` | Colorway |
| `currency` | Currency |
| `productUrl` | URL |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `productUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/stockx-and-goat-sneaker-prices-sales-and-release-dates.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
