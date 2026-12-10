# Lowe's Price, Stock & Specification Scraper: free n8n workflow

A free n8n workflow that runs the [Lowe's Price, Stock & Specification Scraper](https://apify.com/dataspryva/lowes-price-stock-and-specification-scraper) Apify Actor and returns `title`, `brand`, `price`, `originalPrice`, `rating` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Lowe's price, stock scraper
- Platform: Lowe's
- Workflow file: [workflows/lowe-s-price-stock-and-specification-scraper.json](../workflows/lowe-s-price-stock-and-specification-scraper.json) (import link: `https://scraperfinder.com/n8n/lowe-s-price-stock-and-specification-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/lowe-s-price-stock-and-specification-scraper/
- Actor: https://apify.com/dataspryva/lowes-price-stock-and-specification-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/lowe-s-price-stock-and-specification-scraper/

## Watch the Short

- [See Lowe's drill prices in one sheet](https://www.youtube.com/shorts/9XQOM-dOnq4)

## What it does

Search Lowe's products by keyword, browse a category, or fetch details by item ID or URL. Get price, original price, discount percent, stock status, ratings, model number, and full specifications for each product.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | productDetails | What to look up. |
| `searchQueries` | array | no | ["power drill"] | Keywords to search for (mode=search). Each query adds its own discovery results. |
| `category` | string | no | tools | Lowe's department to browse (mode=byCategory). |
| `itemIds` | array | no | [] | Lowe's item numbers (for example 5013207487) or /pd/ product URLs. Used by mode=productDetails. |
| `startUrls` | array | no | [] | Lowe's product, search, or /pl/ category URLs. Used by mode=byUrl, and category URLs are also accepted by mode=byCategory. |
| `storeId` | string | no | 0208 | Four-digit Lowe's store number used for price and stock context. Default 0208 (La Quinta, CA). |
| `zipCode` | string | no | 92253 | Five-digit ZIP code used with the store number for price and stock context. Default 92253. |
| `sortBy` | string | no | featured | How to order the products found in this run. |
| `inStockOnly` | boolean | no | false | Only emit products with at least one fulfilment method available. |
| `onSaleOnly` | boolean | no | false | Only emit products with a current was/sale price. |
| `onShelfOnly` | boolean | no | false | Only emit products with pickup quantity above zero at the selected store. |
| `minPrice` | integer | no |  | Drop products priced below this value. Products without a price are skipped when a price filter is set. |

4 more optional fields on the Actor's Input tab.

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

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `title` | Title |
| `brand` | Brand |
| `price` | Price |
| `originalPrice` | Original Price |
| `inStock` | In Stock |
| `storeNumber` | Store Number |
| `storeQuantity` | Store Quantity |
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
