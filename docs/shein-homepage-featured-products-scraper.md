# Shein Home Feed & ROMWE Fashion Product Scraper: free n8n workflow

A free n8n workflow that runs the [Shein Home Feed & ROMWE Fashion Product Scraper](https://apify.com/vexaloom-labs/shein-homepage-featured-products-scraper) Apify Actor and returns `source`, `title`, `salePrice`, `salePriceText`, `retailPrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Shein home feed scraper
- Platform: Shein
- Workflow file: [workflows/shein-homepage-featured-products-scraper.json](../workflows/shein-homepage-featured-products-scraper.json) (import link: `https://scraperfinder.com/n8n/shein-homepage-featured-products-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/shein-homepage-featured-products-scraper/
- Actor: https://apify.com/vexaloom-labs/shein-homepage-featured-products-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/shein-homepage-featured-products-scraper/

## Watch the Short

- [Track Shein featured prices in one sheet](https://www.youtube.com/shorts/v49XzsQ6pEg)

## What it does

Collect featured products from SHEIN homepages and home feeds across markets, plus search, category and product pages from ROMWE, DAZY and LUVLETTE: prices, discounts, ratings, reviews, sold counts, variants, stock and images.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Which site to collect from. Auto picks SHEIN for the feed modes (featured/homeFeed/all), ROMWE for legacy search/byCategory/byUrl tasks, or the site named in pasted URLs. |
| `mode` | string | no | featured | SHEIN supports featured (root homepage), homeFeed (richer /home feed, available for US, UK, AU, BR, CA, MX, PH, SG, MY, NZ and ZA; other markets fall back to their root homepage)… |
| `countries` | array | no | ["US"] | SHEIN storefronts to read (32 markets, each with local currency and USD comparison prices). ROMWE, DAZY and LUVLETTE currently support the US storefront only. |
| `searchQuery` | string | no | phone case | Keyword for mode=search on ROMWE, DAZY or LUVLETTE (for example `summer dress`, `phone case`). Not used by SHEIN feed modes. |
| `sortBy` | string | no | recommend | Ordering for ROMWE search and category results. Other sources keep their default listing order. |
| `categoryUrl` | string | no |  | Pick a curated category/collection for mode=byCategory. Leave as "Custom URL(s) below" and use `categoryUrls` for any other category page. |
| `categoryUrls` | array | no | [] | Any ROMWE `...-c-.html` category URL or DAZY/LUVLETTE `/category/...` / `/collection/...` URL. Combined with `categoryUrl` when both are set. |
| `productUrls` | array | no | [] | ROMWE, DAZY or LUVLETTE product page URLs to fetch in mode=byUrl (for example `https://us.romwe.com/Some-Product-p-123.html`). |
| `enrichWithPrice` | boolean | no | true | When on, ROMWE/DAZY/LUVLETTE search and category results get a product-page fetch for full details (description, attributes, all variants, size chart, reviews and stock). |
| `minPrice` | number | no |  | Only emit products whose sale price in USD is at least this value. Works across all sources (SHEIN uses its USD equivalent). |
| `maxPrice` | number | no |  | Only emit products whose sale price in USD is at most this value. |
| `minRating` | number | no |  | Only emit products rated at least this value (0-5). Products without a rating yet are always kept. |

4 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "enrichWithPrice": false,
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.2:

| Field | Label |
|---|---|
| `source` | Source |
| `productId` | Product Id |
| `title` | Title |
| `url` | Url |
| `productUrl` | Product Url |
| `countryCode` | Country Code |
| `currency` | Currency |
| `currencySymbol` | Currency Symbol |
| `mainImage` | Main Image |
| `images` | Images |
| `imageUrl` | Image Url |
| `imageUrls` | Image Urls |
| `thumbnailUrl` | Thumbnail Url |
| `salePrice` | Sale Price |
| `salePriceText` | Sale Price Text |
| `retailPrice` | Retail Price |
| `retailPriceText` | Retail Price Text |
| `priceUsd` | Price Usd |
| `retailPriceUsd` | Retail Price Usd |
| `discountPercentage` | Discount Percentage |
| `discountPercent` | Discount Percent |
| `brand` | Brand |
| `productSku` | Product Sku |
| `sku` | Sku |
| `spu` | Spu |
| `catId` | Cat Id |
| `category` | Category |
| `categoryId` | Category Id |
| `categoryPath` | Category Path |
| `rating` | Rating |
| `reviewCount` | Review Count |
| `reviews` | Reviews |
| `soldCount` | Sold Count |
| `salesLabel` | Sales Label |
| `isOnSale` | Is On Sale |
| `inStock` | In Stock |
| `freeReturnEligible` | Free Return Eligible |
| `badges` | Badges |
| `attributes` | Attributes |
| `availableColors` | Available Colors |
| `availableSizes` | Available Sizes |
| `sizeChart` | Size Chart |
| `description` | Description |
| `rewardPoints` | Reward Points |

The full dataset has 4 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `productId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/shein-homepage-featured-products-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
