# Target Store Directory & Multi-Store Pickup Stock Checker: free n8n workflow

A free n8n workflow that runs the [Target Store Directory & Multi-Store Pickup Stock Checker](https://apify.com/crawlyth-forge/target-store-stock-scraper) Apify Actor and returns `mode`, `storeName`, `city`, `stateCode`, `storePrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Target store directory
- Platform: Target
- Workflow file: [workflows/target-store-directory-and-multi-store-pickup-stock-checker.json](../workflows/target-store-directory-and-multi-store-pickup-stock-checker.json) (import link: `https://scraperfinder.com/n8n/target-store-directory-and-multi-store-pickup-stock-checker.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/target-store-directory-and-multi-store-pickup-stock-checker/
- Actor: https://apify.com/crawlyth-forge/target-store-stock-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/target-store-directory-and-multi-store-pickup-stock-checker/

## What it does

Build a Target store directory with coordinates, 14-day hours and in-store services, then check per-store order pickup, Drive Up, ship-to-store and shelf stock for many TCINs, including a state-wide availability map. Cookieless: no login or proxy setup.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | storeDirectory | What to fetch: a store directory with hours and services, stock for stores near one ZIP, or stock for every store in selected states. |
| `location` | string | yes | 10001 | ZIP code, city and state ("Austin, TX"), full state name or abbreviation for a state directory, or "lat,long". Stock modes use the ZIP as the search center. |
| `radiusMiles` | integer | no | 25 | Only stores within this many miles of the ZIP or coordinates are returned. Target publishes at most 20 nearby stores per query. |
| `tcins` | array | no | ["88510030"] | Target item IDs (the number after /A- in a product URL) or full target.com product URLs. Required for both stock modes; ignored by the store directory. |
| `states` | array | no |  | One or more US states for mode=stockAllStores. Each selected state is read from Target's public state store directory and checked store by store. |
| `maxStoresPerItem` | integer | no | 10 | How many of the nearest stores to keep for each TCIN in mode=stockByZip. Target returns at most 20. |
| `maxStoresPerState` | integer | no | 50 | How many stores in each selected state to check in mode=stockAllStores. Lower it to keep large states cheap. |
| `maxItems` | integer | no | 100 | Stop after this many records. Applies to store records and stock rows together. |
| `inStockOnly` | boolean | no | false | Keep only stock rows where the store has units on hand (or a limited-stock status). |
| `includeAisle` | boolean | no | true | Add Target's shelf aisle and block for stores where it publishes them. Adds one request per in-stock row. |
| `includeStorePrice` | boolean | no | true | Add the price at each in-stock store. Adds one request per in-stock row; prices can differ between stores. |

Starter input (edit it in **Configure input**):

```json
{
  "mode": "stockByZip",
  "maxStoresPerItem": 3,
  "location": "10001",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.13:

| Field | Label |
|---|---|
| `mode` | Mode |
| `storeId` | Store Id |
| `storeName` | Store Name |
| `city` | City |
| `stateCode` | State Code |
| `distanceMiles` | Distance Miles |
| `tcin` | Tcin |
| `title` | Title |
| `dpci` | Dpci |
| `upc` | Upc |
| `inStoreStatus` | In Store Status |
| `quantity` | Quantity |
| `quantityBucket` | Quantity Bucket |
| `orderPickupStatus` | Order Pickup Status |
| `driveUpStatus` | Drive Up Status |
| `shipToStoreStatus` | Ship To Store Status |
| `aisle` | Aisle |
| `storePrice` | Store Price |
| `onlineStatus` | Online Status |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/target-store-directory-and-multi-store-pickup-stock-checker.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
