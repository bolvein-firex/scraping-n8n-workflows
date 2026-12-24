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
| `mode` | string | yes | search | What to collect. Legacy Coolblue modes searchProducts, browseCategory and getProductDetails are accepted and mapped to search, categoryBrowse and productDetails. |
| `source` | string | no | auto | Which storefront to collect from. Auto detects Coolblue legacy inputs and pasted product/category URLs; otherwise uses Bol.com. |
| `searchQueries` | array | no | ["laptop"] | One or more keywords to search for (mode=search, or legacy searchProducts). |
| `productUrls` | array | no | [] | Product links, EAN-8/EAN-13 barcodes, numeric product IDs (Bol.com, Coolblue, Alternate) or ASINs (Amazon.nl) for mode=productDetails. |
| `categoryUrls` | array | no | [] | Bol.com/Coolblue/Alternate listing links or numeric Bol.com category IDs, or Amazon.nl search/category URLs, for mode=categoryBrowse (or legacy browseCategory). |
| `marketplace` | string | no | nl | Storefront market: Netherlands (nl) or Belgium (be) for Bol.com, Coolblue, Alternate and Amazon (Amazon.nl / Amazon.com.be). |
| `language` | string | no | nl | Shop language for Bol.com and Coolblue product searches: nl or fr (Coolblue uses French on the Belgian site). |
| `sortBy` | string | no | RELEVANCE | Result ordering. Price sorts use the emitted numeric price; sites map the remaining values to their own ranking sorts. |
| `minPrice` | integer | no |  | Only keep products at or above this price in EUR. |
| `maxPrice` | integer | no |  | Only keep products at or below this price in EUR. |
| `minRating` | number | no |  | Only keep products rated at or above this value on a 0-5 scale (Coolblue 0-10 ratings are converted for comparison). |
| `condition` | string | no | any | Only keep products with this offer condition. |

6 more optional fields on the Actor's Input tab.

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
