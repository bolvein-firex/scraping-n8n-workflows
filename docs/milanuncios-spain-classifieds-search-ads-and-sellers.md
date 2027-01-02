# Milanuncios Spain Classifieds Search, Ads & Sellers: free n8n workflow

A free n8n workflow that runs the [Milanuncios Spain Classifieds Search, Ads & Sellers](https://apify.com/crawlyth-forge/milanuncios-spain-classifieds) Apify Actor and returns `title`, `price`, `priceLabel`, `categoryPath`, `city` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Milanuncios spain classifieds search, ads
- Platform: Milanuncios
- Workflow file: [workflows/milanuncios-spain-classifieds-search-ads-and-sellers.json](../workflows/milanuncios-spain-classifieds-search-ads-and-sellers.json) (import link: `https://scraperfinder.com/n8n/milanuncios-spain-classifieds-search-ads-and-sellers.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/milanuncios-spain-classifieds-search-ads-and-sellers/
- Actor: https://apify.com/crawlyth-forge/milanuncios-spain-classifieds
- Agent skill for the same Actor: https://scraperfinder.com/skills/milanuncios-spain-classifieds-search-ads-and-sellers/

## What it does

Scrape Milanuncios Spain classifieds by category, keyword or URL. Get prices, descriptions, photos, seller details, location, attributes, favorite counts and price history across motors, property and goods.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | What to collect: keyword/category search, full ad details, or seller profiles with their listings. |
| `searchQueries` | array | no | [] | Keywords to search on Milanuncios, one per line (for example bicicleta, piso alquiler, iphone 15). Each query is its own search and the filters below apply to all. |
| `startUrls` | array | no | [] | Paste any Milanuncios search, category, ad, seller or shop URL. Search and category pages keep the filters and sort you set on the site; ad URLs go to detail fetching and… |
| `listingIds` | array | no | [] | Ad numbers (the digits before .htm in an ad URL) or full ad URLs to open in details mode. |
| `sellerIds` | array | no | [] | Seller ids (the number at the end of /anuncios-usuario/... links) or full seller/shop URLs whose listings and profile to collect in sellers mode. |
| `category` | string | no |  | Milanuncios category for search or category mode. Choose any category or leave it on all categories. |
| `categoryOther` | string | no |  | Any category the list does not show: a category id (13), a slug (coches-de-segunda-mano) or a full category URL. Overrides the Category field when filled. |
| `province` | string | no |  | One Spanish province (INE code or name). Leave empty for all of Spain; use Provinces for several. |
| `provinces` | array | no | [] | Additional Spanish provinces, one per line (INE codes 1-52 or names such as Madrid, Barcelona, A Coruña). One search runs per province. The Province field is merged in. |
| `city` | string | no |  | A town name (Vigo, Getafe) or Milanuncios city id. Resolved with Milanuncios' own location dictionary; use together with a province when the name is ambiguous. |
| `priceMin` | integer | no | 0 | Only ads at or above this price. 0 means no minimum. |
| `priceMax` | integer | no | 0 | Only ads at or below this price. 0 means no maximum. |

40 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "bicicleta"
  ],
  "maxItems": 3
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviews` = 30, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.10:

| Field | Label |
|---|---|
| `adId` | Ad Id |
| `title` | Title |
| `price` | Price |
| `priceLabel` | Price Label |
| `categoryPath` | Category Path |
| `city` | City |
| `province` | Province |
| `sellerType` | Seller Type |
| `publishedAt` | Published At |
| `url` | Url |

The full dataset has 4 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/milanuncios-spain-classifieds-search-ads-and-sellers.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
