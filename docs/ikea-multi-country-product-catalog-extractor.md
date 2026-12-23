# IKEA Multi-Country Product Catalog Extractor: free n8n workflow

A free n8n workflow that runs the [IKEA Multi-Country Product Catalog Extractor](https://apify.com/vexaloom-labs/ikea-multi-country-product-catalog-extractor) Apify Actor and returns `name`, `typeName`, `price`, `rating`, `ratingCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: IKEA Multi-Country product catalog scraper
- Platform: IKEA
- Workflow file: [workflows/ikea-multi-country-product-catalog-extractor.json](../workflows/ikea-multi-country-product-catalog-extractor.json) (import link: `https://scraperfinder.com/n8n/ikea-multi-country-product-catalog-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/ikea-multi-country-product-catalog-extractor/
- Actor: https://apify.com/vexaloom-labs/ikea-multi-country-product-catalog-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/ikea-multi-country-product-catalog-extractor/

## Watch the Short

- [Check bookcase prices in one sheet](https://www.youtube.com/shorts/xa7JuBJ6dZQ)

## What it does

Search, browse, or fetch IKEA products across 50+ country storefronts, with paged results, price history, stock availability, designer, materials, measurements, ratings, images, variants, and category breadcrumbs. No API key or proxy needed.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | How to find products. |
| `searchQuery` | string | no | bookcase | Free-text query, e.g. `bookcase`, `BILLY`, `sofa`, `kallax`. Used by Search by keyword. Results are paged from IKEA's own listing API. |
| `productIds` | array | no | [] | IKEA article numbers (e.g. `20522046`). Dots, spaces, and full product URLs are accepted and normalized. One per line. |
| `productUrls` | array | no | [] | Full IKEA product-page URLs, e.g. `https://www.ikea.com/us/en/p/billy-bookcase-white-20522046/`. One per line. The country and language in each URL are used for that product. |
| `category` | string | no |  | IKEA category key. Required by Browse a category; ignored by the other modes. |
| `country` | string | no | us | IKEA market storefront (ISO 3166-1 alpha-2 code). Prices use this market's currency. |
| `language` | string | no | en | Storefront language; falls back to the country's primary language when the combination is not served. |
| `sortBy` | string | no | RELEVANCE | Sort order applied by IKEA's listing API. |
| `minPrice` | integer | no |  | Exclude products priced below this value (storefront currency). Products with no listed price are excluded when this filter is set. |
| `maxPrice` | integer | no |  | Exclude products priced above this value (storefront currency). Products with no listed price are excluded when this filter is set. |
| `minRating` | integer | no |  | Exclude products rated below this value (0-5). Unrated products are kept. |
| `inStockOnly` | boolean | no | false | Exclude products that IKEA marks as out of stock or not sellable online. |

7 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `productId` | Product Id |
| `name` | Name |
| `typeName` | Type Name |
| `price` | Price |
| `rating` | Rating |
| `ratingCount` | Rating Count |
| `availability` | Availability |
| `stockStatus` | Stock Status |
| `categoryPath` | Category Path |
| `country` | Country |
| `productUrl` | Product Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `productId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/ikea-multi-country-product-catalog-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
