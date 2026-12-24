# Shein Homepage & Home Feed Scraper: free n8n workflow

A free n8n workflow that runs the [Shein Homepage & Home Feed Scraper](https://apify.com/vexaloom-labs/shein-homepage-featured-products-scraper) Apify Actor and returns `title`, `url`, `salePrice`, `salePriceText`, `retailPrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Shein homepage scraper
- Platform: Shein
- Workflow file: [workflows/shein-homepage-featured-products-scraper.json](../workflows/shein-homepage-featured-products-scraper.json) (import link: `https://scraperfinder.com/n8n/shein-homepage-featured-products-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/shein-homepage-featured-products-scraper/
- Actor: https://apify.com/vexaloom-labs/shein-homepage-featured-products-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/shein-homepage-featured-products-scraper/

## Watch the Short

- [Track Shein featured prices in one sheet](https://www.youtube.com/shorts/v49XzsQ6pEg)

## What it does

Collect featured products from SHEIN storefront homepages and the richer home feed: local prices, discounts, rating, reviews, sold counts, brand, SKU and images across 32 markets. No login, no proxy.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | featured | Which server-rendered SHEIN feed to collect. The home feed is richer (20 products with SKU, SPU, brand, rating, sold count) and is available for US, UK, AU, BR, CA, MX, PH, SG… |
| `countries` | array | no | ["US"] | One or more SHEIN storefronts to read. Each storefront returns its own products, local currency and USD comparison prices. |
| `maxItems` | integer | no | 100 | Hard cap on records across all selected storefronts. A root homepage carries 6-14 products and a home feed carries 20; the cap trims records after each storefront is read and… |

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `productId` | Product Id |
| `title` | Title |
| `url` | Url |
| `countryCode` | Country Code |
| `currency` | Currency |
| `mainImage` | Main Image |
| `images` | Images |
| `salePrice` | Sale Price |
| `salePriceText` | Sale Price Text |
| `retailPrice` | Retail Price |
| `retailPriceText` | Retail Price Text |
| `priceUsd` | Price Usd |
| `retailPriceUsd` | Retail Price Usd |
| `discountPercentage` | Discount Percentage |
| `catId` | Cat Id |
| `brand` | Brand |
| `productSku` | Product Sku |
| `spu` | Spu |
| `rating` | Rating |
| `reviewCount` | Review Count |
| `soldCount` | Sold Count |
| `salesLabel` | Sales Label |
| `isOnSale` | Is On Sale |
| `badges` | Badges |

The full dataset has 3 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `productId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/shein-homepage-featured-products-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
