# World Market Product Scraper: free n8n workflow

A free n8n workflow that runs the [World Market Product Scraper](https://apify.com/nimbryxo-studio/world-market-product-scraper) Apify Actor and returns `title`, `price`, `originalPrice`, `saleBadge`, `rating` and more as clean, deduped rows for Google Sheets or your next node.

- Job: World Market product scraper
- Platform: World Market
- Workflow file: [workflows/world-market-product-scraper.json](../workflows/world-market-product-scraper.json) (raw: `https://raw.githubusercontent.com/bolvein-firex/scraping-n8n-workflows/main/workflows/world-market-product-scraper.json`)
- Actor: https://apify.com/nimbryxo-studio/world-market-product-scraper
- Agent skill for the same Actor: https://github.com/bolvein-firex/scraping-skills/blob/main/skills/world-market-product-scraper/SKILL.md

## What it does

Get product data from Cost Plus World Market, a US home decor, furniture, and specialty food retailer. Search by keyword or browse by department for price, brand, item number, category, images, availability, and ratings.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. `search` uses a keyword, `byCategory` browses a department or collection, and `byProductUrls` reads the URLs you paste. |
| `searchQuery` | string | no | candle | Keyword to search for (mode=search), e.g. `candle`, `dining chair`, `chocolate`. |
| `category` | string | no |  | A World Market department or curated collection. Use `categoryUrl` instead if you want a sub-category that is not listed here. |
| `categoryUrl` | string | no |  | A worldmarket.com category or collection URL, e.g. `https://www.worldmarket.com/c/furniture/shop-all-furniture/`. Takes priority over `category`. |
| `productUrls` | array | no | [] | Direct worldmarket.com product-page URLs, e.g. `https://www.worldmarket.com/p/-.html`. Up to 500 unique URLs per run. |
| `sortBy` | string | no | bestselling | Sort order for search and department results. `bestselling` and `newArrivals` keep World Market's own listing order. |
| `minPrice` | integer | no |  | Drop products whose current price is below this amount. |
| `maxPrice` | integer | no |  | Drop products whose current price is above this amount. |
| `maxItems` | integer | no | 20 | Hard cap on emitted products (1–500). Search and department pages are read 120 tiles at a time. |
| `storeId` | string | no |  | A World Market store ID such as `store398`. Used only when `includePickup` is enabled. If omitted, the nearest store is resolved from `postalCode`. |
| `postalCode` | string | no |  | US ZIP code used to resolve the nearest store when `storeId` is not set and `includePickup` is enabled. |
| `includeVariants` | boolean | no | true | Include the selectable color, size or fragrance options for products that have them (up to 20). |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.2.1:

| Field | Label |
|---|---|
| `title` | Title |
| `price` | Price |
| `originalPrice` | Original Price |
| `saleBadge` | Sale Badge |
| `brand` | Brand |
| `sku` | Sku |
| `availability` | Availability |
| `pickupStatus` | Pickup Status |
| `rating` | Rating |
| `reviewCount` | Review Count |
| `productUrl` | Product Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `productUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://raw.githubusercontent.com/bolvein-firex/scraping-n8n-workflows/main/workflows/world-market-product-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
