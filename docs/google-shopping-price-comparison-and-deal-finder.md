# Google Shopping & Multi-Source Price Comparison Scraper: free n8n workflow

A free n8n workflow that runs the [Google Shopping & Multi-Source Price Comparison Scraper](https://apify.com/vexaloom-labs/google-shopping-price-comparison-and-deal-finder) Apify Actor and returns `source`, `title`, `price`, `rating`, `reviewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google Shopping price comparison
- Platform: Google Shopping
- Workflow file: [workflows/google-shopping-price-comparison-and-deal-finder.json](../workflows/google-shopping-price-comparison-and-deal-finder.json) (import link: `https://scraperfinder.com/n8n/google-shopping-price-comparison-and-deal-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-shopping-price-comparison-and-deal-finder/
- Actor: https://apify.com/vexaloom-labs/google-shopping-price-comparison-and-deal-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-shopping-price-comparison-and-deal-finder/

## What it does

Compare product prices across Google Shopping, PriceRunner, PriceSpy, Geizhals and Kakaku by keyword or product URL. Collect seller offers, shipping and totals, price ranges, specifications and price history.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Which price comparison source to query. Auto-detect picks PriceRunner for legacy PriceRunner fields or pasted product URLs and Google Shopping otherwise. |
| `mode` | string | no | search | What to collect: keyword search, product lookup by ID/URL, deals, or category browse. productPrices/productDetails and categoryBrowse are accepted aliases. |
| `queries` | array | no |  | Product keywords for search, deals and category mode. Legacy keyword/query keys are mapped in code. |
| `productIds` | array | no |  | Product or catalog IDs, viewer URLs, or product comparison page URLs. Google accepts IDs or viewer URLs; PriceRunner, PriceSpy, Geizhals and Kakaku accept their product URLs… |
| `category` | string | no |  | Department for category mode. Google and PriceRunner share consumer departments; Geizhals uses geizhalsCategory. |
| `geizhalsCategory` | string | no |  | Product category for Geizhals category mode (source=geizhals, mode=category). |
| `countryCode` | string | no | us | Market used for the domain, location hint and default price currency. Google supports 48 countries; PriceRunner uses uk/se/dk; PriceSpy uses uk/se/dk/no; Geizhals uses de/at… |
| `languageCode` | string | no | en | Interface and result language for Google Shopping (hl parameter). |
| `sortBy` | string | no |  | Client-side sort of the collected rows. Google ignores server-side sort on this page; other sources are sorted the same way after collection. |
| `condition` | string | no |  | Condition hint sent to Google and verified when the result card shows a condition. |
| `minPrice` | integer | no |  | Minimum price in the detected local currency. Applied through a Google shoprs filter where supported and verified on every output row. |
| `maxPrice` | integer | no |  | Maximum price in the detected local currency. Applied through a Google shoprs filter where supported and verified on every output row. |

7 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "search",
  "queries": [
    "wireless earbuds"
  ],
  "countryCode": "us",
  "maxResultsPerQuery": 25,
  "includePriceHistory": false
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxResultsPerQuery` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Product |
| `price` | Price |
| `currency` | Currency |
| `merchant` | Merchant |
| `rating` | Rating |
| `reviewCount` | Reviews |

The full dataset has 47 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `productId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-shopping-price-comparison-and-deal-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
