# Bol.com & Coolblue Product Price and Stock Extractor: free n8n workflow

A free n8n workflow that runs the [Bol.com & Coolblue Product Price and Stock Extractor](https://apify.com/dataspryva/bol-com-product-search-price-and-stock-extractor) Apify Actor and returns `source`, `title`, `price`, `listPrice`, `rating` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Bol.com & coolblue product price and stock scraper
- Platform: Bol.com
- Workflow file: [workflows/bol-com-product-search-price-and-stock-extractor.json](../workflows/bol-com-product-search-price-and-stock-extractor.json) (import link: `https://scraperfinder.com/n8n/bol-com-product-search-price-and-stock-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/bol-com-product-search-price-and-stock-extractor/
- Actor: https://apify.com/dataspryva/bol-com-product-search-price-and-stock-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/bol-com-product-search-price-and-stock-extractor/

## Watch the Short

- [Catch laptop price errors before you price](https://www.youtube.com/shorts/WJTdGkArWLY)

## What it does

Search Bol.com, Coolblue, Alternate and Amazon.nl/Amazon.com.be products in the Netherlands and Belgium by keyword, category, EAN, ASIN or URL. Get prices, discounts, stock, sellers, ratings, images and specifications for Dutch and Belgian ecommerce research.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect from Bol.com. |
| `searchQueries` | array | no | ["laptop"] | One or more keywords to search for (mode=search). |
| `productUrls` | array | no | [] | Bol.com product links, EAN-8/EAN-13 barcodes, or numeric product IDs (mode=productDetails). |
| `categoryUrls` | array | no | [] | Bol.com listing links or numeric category IDs (mode=categoryBrowse). |
| `marketplace` | string | no | nl | Which Bol.com shop to use for keyword searches and numeric category IDs. |
| `language` | string | no | nl | Shop language for keyword searches and numeric category IDs. |
| `sortBy` | string | no | RELEVANCE | Result ordering for search and browsing. Price sorts use the emitted numeric price; RATING_ASC follows Bol's rating score, not the visible average. |
| `minPrice` | integer | no |  | Only keep products at or above this price. |
| `maxPrice` | integer | no |  | Only keep products at or below this price. |
| `minRating` | number | no |  | Only keep products rated at or above this value (0-5). |
| `condition` | string | no | any | Only keep products with this offer condition. |
| `inStockOnly` | boolean | no | false | Only keep products that are currently in stock. |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `source` | Source |
| `productId` | Product Id |
| `title` | Title |
| `brand` | Brand |
| `price` | Price |
| `currency` | Currency |
| `listPrice` | List Price |
| `rating` | Rating |
| `reviewCount` | Review Count |
| `inStock` | In Stock |
| `productUrl` | Product Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `productId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/bol-com-product-search-price-and-stock-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
