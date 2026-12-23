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
| `mode` | string | no | search | What to collect: keyword search, product lookup by ID/viewer URL, deals, or a department category. |
| `queries` | array | no |  | Product keywords for search/deals mode. Ignored in product mode; optional in category mode. |
| `productIds` | array | no |  | Google Shopping catalog IDs, product IDs, product viewer URLs, or legacy /shopping/product/ URLs. Used in product mode. |
| `category` | string | no |  | Google Shopping department for category mode. |
| `countryCode` | string | no | us | Country used for the Google domain, UULE location and price hint. The actual currency is always detected from the response, never relabelled. |
| `languageCode` | string | no | en | Interface and result language (hl parameter). |
| `sortBy` | string | no |  | Client-side sort of the collected rows. Google ignores server-side sort on this page. |
| `condition` | string | no |  | Condition hint sent to Google and verified when the result card shows a condition. |
| `minPrice` | integer | no |  | Minimum price in the detected local currency. Applied through a shoprs filter and verified on every output row. |
| `maxPrice` | integer | no |  | Maximum price in the detected local currency. Applied through a shoprs filter and verified on every output row. |
| `onSale` | boolean | no | false | Ask Google for discounted products and keep rows with an observed original price or discount. |
| `freeShipping` | boolean | no | false | Ask Google for free-shipping products and keep rows whose delivery text says free. |

5 more optional fields on the Actor's Input tab.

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
