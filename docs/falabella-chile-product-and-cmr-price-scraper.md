# Falabella Chile Product & CMR Price Scraper: free n8n workflow

A free n8n workflow that runs the [Falabella Chile Product & CMR Price Scraper](https://apify.com/crawlyth-forge/falabella-chile-product-and-cmr-price-scraper) Apify Actor and returns `title`, `brand`, `price`, `originalPrice`, `cmrPrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Falabella chile product scraper
- Platform: Falabella
- Workflow file: [workflows/falabella-chile-product-and-cmr-price-scraper.json](../workflows/falabella-chile-product-and-cmr-price-scraper.json) (import link: `https://scraperfinder.com/n8n/falabella-chile-product-and-cmr-price-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/falabella-chile-product-and-cmr-price-scraper/
- Actor: https://apify.com/crawlyth-forge/falabella-chile-product-and-cmr-price-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/falabella-chile-product-and-cmr-price-scraper/

## What it does

Extract Falabella Chile products by keyword, category, or product ID: regular and CMR-card prices, discounts, ratings, seller details, images and specifications, with price, rating, brand and shipping filters.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | search = keyword search. category = browse a category listing page. productDetails = fetch full detail for specific product IDs/URLs. |
| `searchQuery` | string | no | laptop | Keyword to search for on Falabella.com, e.g. 'laptop' or 'zapatillas'. |
| `categoryId` | string | no | cat70057 | Falabella category ID or full category URL, e.g. 'cat70057' (Notebooks) or `https://www.falabella.com/falabella-cl/category/cat70057/Notebooks.` |
| `productIds` | array | no | ["152414961"] | Falabella numeric product IDs or full product URLs to fetch full detail for. |
| `productUrls` | array | no |  | Full Falabella product URLs to fetch full detail for (alternative to productIds). |
| `sortBy` | string | no | relevance | How results are ordered by Falabella before client-side filters are applied. |
| `minPrice` | integer | no |  | Only include products priced at or above this amount, in Chilean pesos (CLP). |
| `maxPrice` | integer | no |  | Only include products priced at or below this amount, in Chilean pesos (CLP). |
| `minRating` | number | no |  | Only include products with a customer rating at or above this value (0-5). Products with no rating data are always included. |
| `minDiscountPercent` | integer | no |  | Only include products discounted by at least this percentage. Products with no discount data are always included. |
| `brand` | string | no |  | Only include products whose brand name contains this text (case-insensitive), e.g. 'samsung'. |
| `onlyBestSeller` | boolean | no | false | Only include products flagged as best-sellers by Falabella. |

4 more optional fields on the Actor's Input tab.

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
| `title` | Title |
| `brand` | Brand |
| `price` | Price |
| `originalPrice` | Original Price |
| `cmrPrice` | Cmr Price |
| `discountPercent` | Discount Percent |
| `rating` | Rating |
| `sellerName` | Seller Name |
| `productUrl` | Product Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `productUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/falabella-chile-product-and-cmr-price-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
