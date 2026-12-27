# Wayfair, Pottery Barn & Dunelm Furniture Price Tracker: free n8n workflow

A free n8n workflow that runs the [Wayfair, Pottery Barn & Dunelm Furniture Price Tracker](https://apify.com/xyrelith-data/wayfair-furniture-price-stock-and-review-extractor) Apify Actor and returns `source`, `siteName`, `price`, `previousPrice`, `ratingValue` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Wayfair, pottery barn
- Platform: Wayfair,
- Workflow file: [workflows/wayfair-pottery-barn-and-dunelm-furniture-price-tracker.json](../workflows/wayfair-pottery-barn-and-dunelm-furniture-price-tracker.json) (import link: `https://scraperfinder.com/n8n/wayfair-pottery-barn-and-dunelm-furniture-price-tracker.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/wayfair-pottery-barn-and-dunelm-furniture-price-tracker/
- Actor: https://apify.com/xyrelith-data/wayfair-furniture-price-stock-and-review-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/wayfair-pottery-barn-and-dunelm-furniture-price-tracker/

## Watch the Short

- [Your sofa price sheet is ready to refresh](https://www.youtube.com/shorts/pz8LDjzt3jw)

## What it does

Track furniture, home decor, mattress and bedding prices across Wayfair, Pottery Barn, West Elm, Dunelm, Article, At Home, Casper, Floyd and Brooklinen, with sale prices, stock, ratings, reviews, dimensions, materials and variants.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | How to find products. search: keyword search. byUrl: paste any supported storefront search, category, brand, collection, or product URL(s) — source is auto-detected from the URL… |
| `source` | string | no | wayfair | Which retailer to scrape. wayfair (wayfair.com/.ca/.co.uk/.ie), article (article.com), athome (athome.com), casper (casper.com), dunelm (dunelm.com), potterybarn… |
| `country` | string | no | com | Wayfair regional domain. com=US, ca=Canada, co.uk=UK, ie=Ireland. (Wayfair.de shut down in 2020 and is not supported.) Any other value falls back to wayfair.com and the run log… |
| `text` | string | no | sofa | Free-text keyword used in search mode (all sources). Examples: "sofa", "office chair", "throw pillow", "area rug". |
| `category` | string | no | furniture | Category, department or collection family to browse in byCategory mode. Values are storefront-specific: the list includes every supported category of every source (for example… |
| `urls` | array | no | [] | Direct URLs for any supported storefront (search results, category, collection, brand, or product detail page). |
| `brand` | string | no |  | Brand or manufacturer name, exactly as it appears on Wayfair (e.g. "Latitude Run", "Wade Logan", "Hokku Designs"). Results are filtered to that brand. |
| `skus` | array | no | [] | Product identifiers for byProduct or reviews mode: Wayfair SKUs (e.g. "W117431613"), Article numeric product IDs, or Casper/Floyd/Brooklinen product handles. |
| `collectionId` | string | no |  | Article named furniture collection/line to browse in byCollection mode, in `/` format (e.g. `228/timber`, `9/ceni`) or a full collection URL. Article publishes 300+ collections. |
| `sortBy` | string | no | relevance | Result ordering. Wayfair supports all values; other storefronts map shared meanings (price, rating, newest, title, biggest discount) and fall back to their native relevance order… |
| `priceMin` | integer | no |  | Drop products priced below this value (in the selected storefront's currency: USD for US sites, GBP for Dunelm). Leave empty for no lower bound. |
| `priceMax` | integer | no |  | Drop products priced above this value (in the selected storefront's currency). Leave empty for no upper bound. |

16 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "priceMin": 0,
  "priceMax": 500,
  "ratingMin": 4,
  "maxReviews": 25,
  "maxItems": 5,
  "maxPagesPerListing": 2
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviews` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `siteName` | Site Name |
| `title` | Title |
| `name` | Name |
| `sku` | Sku |
| `brand` | Brand |
| `price` | Price |
| `previousPrice` | Previous Price |
| `currency` | Currency |
| `stockStatus` | Stock Status |
| `isPurchasable` | Is Purchasable |
| `ratingValue` | Rating Value |
| `reviewCount` | Review Count |
| `category` | Category |
| `subCategory` | Sub Category |
| `country` | Country |
| `productUrl` | Product Url |
| `reviewId` | Review Id |
| `rating` | Rating |
| `date` | Date |
| `body` | Body |
| `productTitle` | Product Title |
| `productSku` | Product Sku |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `reviewId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/wayfair-pottery-barn-and-dunelm-furniture-price-tracker.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
