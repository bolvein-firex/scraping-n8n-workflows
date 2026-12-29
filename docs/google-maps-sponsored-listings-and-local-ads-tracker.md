# Google Maps Sponsored Listings & Local Ads Tracker: free n8n workflow

A free n8n workflow that runs the [Google Maps Sponsored Listings & Local Ads Tracker](https://apify.com/crawlyth-forge/google-maps-sponsored-listings) Apify Actor and returns `advertiserName`, `location`, `adPosition`, `rating`, `reviewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google Maps sponsored listings
- Platform: Google Maps
- Workflow file: [workflows/google-maps-sponsored-listings-and-local-ads-tracker.json](../workflows/google-maps-sponsored-listings-and-local-ads-tracker.json) (import link: `https://scraperfinder.com/n8n/google-maps-sponsored-listings-and-local-ads-tracker.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-maps-sponsored-listings-and-local-ads-tracker/
- Actor: https://apify.com/crawlyth-forge/google-maps-sponsored-listings
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-maps-sponsored-listings-and-local-ads-tracker/

## What it does

Track who advertises on Google Maps. Find sponsored cards for any keyword and market, with the advertiser, ad copy, call to action, place ID/CID, rating, address, landing domain and organic rank.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `searchQueries` | array | yes |  | Commercial keywords or trades, e.g. "personal injury lawyer", "plumber", "hair salon manhattan". One search runs per keyword x location. |
| `mode` | string | no | search | search returns every sponsored card/provider found in this run. monitor remembers advertisers per query and market in a persistent store and returns only new ones. |
| `adSource` | string | no | auto | Google Maps sponsored cards are auction-based and rotate, so some searches return none. Auto falls back to Google Local Services Ads providers for that query. |
| `locations` | array | no |  | Optional city, address, or "lat,lng" (e.g. 40.758,-73.9855). Text locations are appended to the keyword; coordinates are used as the map camera. |
| `language` | string | no | en | Interface and result language. Local Services Ads supports English, French, German, Italian, Spanish and Dutch; other languages fall back to English for that source. |
| `countryCode` | string | no | US | Market/country for the search. Local Services Ads supports US, CA, GB, IE, DE, FR, IT, ES, AT, BE and CH; other countries fall back to the US for that source. |
| `repeats` | integer | no | 3 | How many times to request each Maps search when looking for sponsored cards. Three repeats catch most rotating slots; raise it for high-value campaigns. |
| `zoom` | integer | no | 13 | Zoom level for coordinate locations. 13 is a city-level view; higher values narrow the search area. |
| `minRating` | string | no | any | Keep advertisers at or above this rating. Records without a rating pass through. Also sent to Local Services Ads as its rating filter. |
| `minReviews` | integer | no | 0 | Keep advertisers with at least this many reviews. 0 disables the filter. |
| `minYearsInBusiness` | integer | no | 0 | Local Services Ads only: keep providers with at least this many years in business. 0 disables the filter. |
| `hours` | string | no | any | Local Services Ads only: apply Google's opening-hours filter to providers. |

6 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "adSource": "localServices",
  "searchQueries": [
    "plumber in austin tx"
  ],
  "repeats": 1,
  "maxProfileLookups": 0,
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.8:

| Field | Label |
|---|---|
| `advertiserName` | Advertiser Name |
| `location` | Location |
| `adPosition` | Ad Position |
| `callToAction` | Call To Action |
| `displayUrl` | Display Url |
| `rating` | Rating |
| `reviewCount` | Review Count |
| `organicRank` | Organic Rank |
| `placeId` | Place Id |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `placeId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-maps-sponsored-listings-and-local-ads-tracker.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
