# Wallapop Listings by Keyword, Item & Seller: free n8n workflow

A free n8n workflow that runs the [Wallapop Listings by Keyword, Item & Seller](https://apify.com/dataspryva/wallapop-listings-by-keyword-item-and-seller) Apify Actor and returns `title`, `price`, `condition`, `city`, `views` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Wallapop listings
- Platform: Wallapop
- Workflow file: [workflows/wallapop-listings-by-keyword-item-and-seller.json](../workflows/wallapop-listings-by-keyword-item-and-seller.json) (import link: `https://scraperfinder.com/n8n/wallapop-listings-by-keyword-item-and-seller.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/wallapop-listings-by-keyword-item-and-seller/
- Actor: https://apify.com/dataspryva/wallapop-listings-by-keyword-item-and-seller
- Agent skill for the same Actor: https://scraperfinder.com/skills/wallapop-listings-by-keyword-item-and-seller/

## Watch the Short

- [Compare secondhand phone listings in one sheet](https://www.youtube.com/shorts/EJCzy_P_cWk)

## What it does

Scrape Wallapop listings by keyword, category, item URL or seller across Spain, Italy and Portugal. Returns prices, condition, images, location, shipping, views, favorites, seller ratings and profiles, with no login or proxy setup.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch from Wallapop. |
| `keywords` | array | no | ["iphone"] | One or more search phrases. Each keyword is searched separately and results are merged without duplicates (mode=search). |
| `itemUrls` | array | no | [] | Wallapop item URLs or raw item IDs (mode=itemDetails). |
| `sellerIds` | array | no | [] | Seller IDs, profile URLs or item URLs whose seller should be used (mode=sellerListings and sellerProfile). |
| `country` | string | no | ES | Market centre used when latitude and longitude are empty. |
| `latitude` | number | no |  | Optional search centre latitude. Leave empty to use the country centre. |
| `longitude` | number | no |  | Optional search centre longitude. Leave empty to use the country centre. |
| `category` | string | no |  | Top-level Wallapop category (mode=search). |
| `subcategory` | string | no |  | Optional subcategory. It can be used alone or together with a category (mode=search). |
| `orderBy` | string | no | most_relevance | Result order (mode=search). |
| `minPrice` | integer | no |  | Minimum asking price (mode=search). |
| `maxPrice` | integer | no |  | Maximum asking price (mode=search). |

9 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "includeSellerDetails": false,
  "includeReviews": false,
  "maxReviews": 25,
  "maxItems": 1,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviews` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `title` | Title |
| `price` | Price |
| `currency` | Currency |
| `condition` | Condition |
| `city` | City |
| `country` | Country |
| `seller` | Seller |
| `views` | Views |
| `itemUrl` | Item Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/wallapop-listings-by-keyword-item-and-seller.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
