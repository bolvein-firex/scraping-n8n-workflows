# Walmart, Ross & Grocery Outlet Store Locator and Sellers: free n8n workflow

A free n8n workflow that runs the [Walmart, Ross & Grocery Outlet Store Locator and Sellers](https://apify.com/xyrelith-data/walmart-stores-sellers-scraper) Apify Actor and returns `source`, `name`, `storeName`, `city`, `phone` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Walmart, ross
- Platform: Walmart
- Workflow file: [workflows/walmart-store-finder-and-marketplace-seller-scraper.json](../workflows/walmart-store-finder-and-marketplace-seller-scraper.json) (import link: `https://scraperfinder.com/n8n/walmart-store-finder-and-marketplace-seller-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/walmart-store-finder-and-marketplace-seller-scraper/
- Actor: https://apify.com/xyrelith-data/walmart-stores-sellers-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/walmart-store-finder-and-marketplace-seller-scraper/

## Watch the Short

- [Build a Walmart store list you can refresh](https://www.youtube.com/shorts/TDuEw8PwtnA)

## What it does

Map retail store locations from Walmart, Ross, Grocery Outlet, Coop Sverige, Wegmans, Target and IKEA with addresses, phone, hours, services and coordinates, plus Walmart marketplace seller profiles, ratings, reviews and catalogs.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | stores | What to collect. Unified modes: `stores` (IDs/URLs), `storeDirectory` (browse/nearby/filters), Walmart `sellers`/`sellerReviews`, and website `siteSearch`/`sitePages`. |
| `source` | string | no | walmart | Which store network to read. `auto` detects the site from pasted store, seller or page URLs. Leave `walmart` for the classic Walmart store and marketplace modes. |
| `searchQuery` | string | no |  | Depends on the source and mode: an address/city/ZIP for Ross or Target nearby store searches, a keyword for Coop store search or Wegmans/IKEA store directory, a Walmart directory… |
| `storeIds` | array | no | [] | Store IDs or store page URLs. Used in `stores` mode by Walmart, Coop, Wegmans, Target and IKEA, and as a store lookup filter for Grocery Outlet. |
| `urls` | array | no | [] | Website page URLs to fetch directly in `sitePages` mode (Ross, Grocery Outlet). Leave empty with source=groceryoutlet to browse all published pages or posts. |
| `states` | array | no | [] | US state codes or names, e.g. `AR` or `Arkansas`. Walmart walks these states' store directory; Ross and Target browse these states; all US store sources keep only matching stores. |
| `cities` | array | no | [] | City names, with or without a state, e.g. `Bentonville, AR` or `Rogers`. Used by Walmart's directory lookup and as a location/keyword filter across sources. (mode=storeDirectory) |
| `zipCodes` | array | no | [] | US ZIP codes. Walmart resolves them to its directory cities; Ross and Target search near each ZIP; other store sources filter by postal code. (mode=storeDirectory) |
| `postalCodePrefix` | string | no |  | Keep stores whose postal code starts with this prefix, e.g. `111` for central Stockholm (Coop) or `14` for western New York (Wegmans). (mode=storeDirectory) |
| `market` | string | no | us | Country market for source=ikea (52 verified markets with live store metadata), e.g. `us`, `gb`, `de`, `se`, `jp`, `cn`. (mode=storeDirectory, stores) |
| `storeFormat` | string | no | any | Only keep Walmart stores of this format; other sources keep records whose storeFormat matches when known. (mode=storeDirectory) |
| `requiredService` | string | no | any | Only keep Walmart stores that offer this service or capability; other sources match records when the field exists. (mode=storeDirectory) |

22 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "storeIds": [
    "5260"
  ],
  "includeNearbyStores": false,
  "maxCatalogItems": 0,
  "maxReviews": 25,
  "maxItems": 1,
  "mode": "stores",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviews` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.7:

| Field | Label |
|---|---|
| `source` | Source |
| `storeId` | Store Id |
| `name` | Name |
| `storeName` | Store Name |
| `city` | City |
| `state` | State |
| `postalCode` | Postal Code |
| `phone` | Phone |
| `storeUrl` | Store Url |

The full dataset has 18 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/walmart-store-finder-and-marketplace-seller-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
