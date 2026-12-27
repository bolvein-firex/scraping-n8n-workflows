# Petrovich & Lemanapro Building Materials Price Scraper: free n8n workflow

A free n8n workflow that runs the [Petrovich & Lemanapro Building Materials Price Scraper](https://apify.com/vexaloom-labs/petrovich-building-materials-scraper) Apify Actor and returns `source`, `title`, `price`, `brand`, `sku` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Petrovich & lemanapro building materials price scraper
- Platform: Petrovich
- Workflow file: [workflows/petrovich-and-lemanapro-building-materials-price-scraper.json](../workflows/petrovich-and-lemanapro-building-materials-price-scraper.json) (import link: `https://scraperfinder.com/n8n/petrovich-and-lemanapro-building-materials-price-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/petrovich-and-lemanapro-building-materials-price-scraper/
- Actor: https://apify.com/vexaloom-labs/petrovich-building-materials-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/petrovich-and-lemanapro-building-materials-price-scraper/

## What it does

Search Russian building materials and home improvement retailers Petrovich and Lemanapro by keyword, category, brand, SKU or URL: club and regular prices, discounts, specs, dimensions, per-store stock and delivery estimates.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect. Search finds products by keyword; Browse a category pages through a catalog category; Product details fetches specific product pages; Reviews collects customer… |
| `source` | string | no | auto | Which retailer to query. `auto` detects the source from pasted URLs (petrovich.ru, lemanapro.ru, maxidom.ru) or legacy fields and otherwise uses Petrovich. |
| `searchQuery` | string | no |  | Free-text query (mode=search), e.g. `кабель`, `ламинат`, `дрель`. Lemanapro defaults to `ламинат` and Maxidom to `дрель` when omitted; Petrovich requires a query. |
| `searchQueries` | array | no | [] | Optional list of additional free-text queries for mode=search. Combined with `searchQuery`; useful for batch price checks across several terms. |
| `categoryUrls` | array | no | [] | Category inputs for mode=byCategory and categoryInfo. Petrovich: catalog URLs or numeric codes (e.g. `https://petrovich.ru/catalog/10042/` or 10042). |
| `category` | string | no |  | Curated Lemanapro top-level category. Use `customCategorySlug` for any other Lemanapro category slug from its catalogue URL. Only used for Lemanapro. |
| `customCategorySlug` | string | no |  | Any Lemanapro catalogue slug as it appears in `https://lemanapro.ru/catalogue//.` Overrides the curated `category` dropdown for Lemanapro. |
| `productUrls` | array | no | [] | Product pages for mode=productDetails and reviews. Petrovich: full URLs or numeric IDs (e.g. `https://petrovich.ru/product/1181179/` or 1181179). |
| `productSkus` | array | no | [] | Article/SKU numbers to look up directly. Petrovich numeric product codes, Lemanapro article numbers (LM codes) and Maxidom codes/article numbers are resolved through each source's… |
| `city` | string | no | spb | City or region for prices and stock. Petrovich supports spb, moscow, ekaterinburg and kazan. Lemanapro supports all 57 listed Russian regions for per-store stock and delivery. |
| `sortBy` | string | no | popular | Order for product listings. Petrovich uses its API's relevance and price sorts and applies rating/reviews/title/discount ordering client-side; Lemanapro maps to the site's sort… |
| `brand` | string | no |  | Optional brand filter (name or slug). Applied by Petrovich, Lemanapro and Maxidom to product listings and details. |

14 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "кабель",
  "maxReviewsPerProduct": 3,
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Title |
| `price` | Price |
| `currency` | Currency |
| `brand` | Brand |
| `sku` | Sku |
| `availability` | Availability |
| `productUrl` | Product Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `productUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/petrovich-and-lemanapro-building-materials-price-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
