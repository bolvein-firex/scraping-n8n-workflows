# Lowe's, Menards, Toolstation & OBI Home Improvement Prices: free n8n workflow

A free n8n workflow that runs the [Lowe's, Menards, Toolstation & OBI Home Improvement Prices](https://apify.com/dataspryva/lowes-price-stock-and-specification-scraper) Apify Actor and returns `source`, `title`, `price`, `originalPrice`, `rating` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Lowe's, menards, toolstation
- Platform: Lowe's
- Workflow file: [workflows/lowe-s-price-stock-and-specification-scraper.json](../workflows/lowe-s-price-stock-and-specification-scraper.json) (import link: `https://scraperfinder.com/n8n/lowe-s-price-stock-and-specification-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/lowe-s-price-stock-and-specification-scraper/
- Actor: https://apify.com/dataspryva/lowes-price-stock-and-specification-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/lowe-s-price-stock-and-specification-scraper/

## Watch the Short

- [See Lowe's drill prices in one sheet](https://www.youtube.com/shorts/9XQOM-dOnq4)

## What it does

Track home improvement prices and stock across Lowe's, Menards, Sutherlands, Toolstation UK, OBI Germany and Zoro by keyword, department, SKU or URL. Get sale prices, rebates, store stock, fulfilment, ratings, images and specs.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | productDetails | What to look up. Use search for keywords, byCategory for a department or category, productDetails or bySku for exact IDs/URLs, byUrl for pasted links, and byBrand for a brand… |
| `source` | string | no | auto | Retailer to scrape. `auto` detects the retailer from pasted URLs and uses Lowe's when no URL is supplied, so existing Lowe's tasks keep working. |
| `searchQueries` | array | no | ["power drill"] | Keywords to search for (mode=search). Each query adds results; duplicates are removed. |
| `category` | string | no | tools | Department or category for mode=byCategory. Shared categories are mapped to each retailer's own taxonomy; use categoryCustom for a store-specific path, ID or URL. |
| `categoryCustom` | string | no |  | Overrides the category select with a retailer-specific department name, category ID or category URL (mode=byCategory). |
| `itemIds` | array | no | [] | Exact product identifiers or product URLs for mode=productDetails or mode=bySku. Lowe's item numbers, Menards item IDs, Sutherlands SKUs, Toolstation product codes and OBI/Zoro… |
| `startUrls` | array | no | [] | Product, search or category URLs for mode=byUrl. In auto mode the retailer is detected from each URL host, and mixed retailers can be supplied together. |
| `storeId` | string | no | 0208 | Four-digit Lowe's store number used for Lowe's price and stock context (source=lowes / auto). Default 0208 (La Quinta, CA). |
| `zipCode` | string | no | 92253 | Five-digit ZIP code used with the Lowe's store number for price and stock context (source=lowes / auto). Default 92253. |
| `sortBy` | string | no | featured | How to order the products returned in this run. |
| `inStockOnly` | boolean | no | false | Only emit products that the source marks as in stock. |
| `onSaleOnly` | boolean | no | false | Only emit products with a current sale, discount or rebate below the regular price. |

9 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "itemIds": [
    "5013207487"
  ],
  "includeDetails": false,
  "maxItems": 25,
  "mode": "productDetails"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.2:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Title |
| `brand` | Brand |
| `price` | Price |
| `currency` | Currency |
| `originalPrice` | Original Price |
| `inStock` | In Stock |
| `rating` | Rating |
| `reviewCount` | Review Count |
| `url` | Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/lowe-s-price-stock-and-specification-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
