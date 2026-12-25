# Zillow Distressed Property Finder by City or ZIP: free n8n workflow

A free n8n workflow that runs the [Zillow Distressed Property Finder by City or ZIP](https://apify.com/dataspryva/zillow-distressed-property-finder-by-city-or-zip) Apify Actor and returns `url`, `address`, `city`, `state`, `price` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Zillow distressed property
- Platform: Zillow
- Workflow file: [workflows/zillow-distressed-property-finder-by-city-or-zip.json](../workflows/zillow-distressed-property-finder-by-city-or-zip.json) (import link: `https://scraperfinder.com/n8n/zillow-distressed-property-finder-by-city-or-zip.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/zillow-distressed-property-finder-by-city-or-zip/
- Actor: https://apify.com/dataspryva/zillow-distressed-property-finder-by-city-or-zip
- Agent skill for the same Actor: https://scraperfinder.com/skills/zillow-distressed-property-finder-by-city-or-zip/

## Watch the Short

- [Find distressed listings without the tab hunt](https://www.youtube.com/shorts/4Km7Xc_ex-w)

## What it does

Find foreclosure, pre-foreclosure, bank-owned, and auction properties on Zillow by city, neighborhood, or ZIP, with price, Zestimate, tax value, and property specs for each listing.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `locations` | array | no |  | US locations to search, one per line: a city ("Austin, TX"), ZIP code ("78701"), neighborhood ("Hyde Park, Austin, TX") or county ("Travis County, TX"). |
| `startUrls` | array | no |  | Zillow search pages to scrape instead of (or in addition to) locations. The distress filter is layered on top of whatever the URL already filters. |
| `distressTypes` | array | no |  | Which distressed listing categories to return. Leave empty for all four. |
| `priceMin` | integer | no |  | Lower bound on the listing price. Leave blank for no minimum. |
| `priceMax` | integer | no |  | Upper bound on the listing price. Leave blank for no maximum. |
| `bedsMin` | number | no |  | Only include properties with at least this many bedrooms. Leave blank for no minimum. |
| `bathsMin` | number | no |  | Only include properties with at least this many bathrooms (decimals allowed, e.g. 1.5). Leave blank for no minimum. |
| `homeTypes` | array | no |  | Limit results to specific property types. Leave empty for all types. |
| `daysOnZillow` | string | no | any | Only include listings that have been on Zillow within this window. |
| `sortBy` | string | no | relevance | Order in which Zillow returns the listings. |
| `includeDetails` | boolean | no | true | Open each listing's detail page for the listing agent, photos, description, year built and distress flags. Adds one request per listing; rows still return without it. |
| `includeAuctionDetails` | boolean | no | false | For auction listings whose page links to auction.com, also read that public page for the auction date/time, occupancy, starting bid and lender/attorney details. |

1 more optional field on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "locations": [
    "Austin, TX"
  ],
  "distressTypes": [
    "foreclosure"
  ],
  "includeDetails": false,
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `url` | URL |
| `distressType` | Type |
| `address` | Address |
| `city` | City |
| `state` | State |
| `price` | Price $ |
| `beds` | Beds |
| `baths` | Baths |
| `taxAssessedValue` | Tax Assessed Value |

The full dataset has 46 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/zillow-distressed-property-finder-by-city-or-zip.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
