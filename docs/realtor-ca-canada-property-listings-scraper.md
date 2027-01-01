# REALTOR.ca Canada Property Listings Scraper: free n8n workflow

A free n8n workflow that runs the [REALTOR.ca Canada Property Listings Scraper](https://apify.com/xyrelith-data/realtor-ca-property-listings-scraper) Apify Actor and returns `mlsNumber`, `priceDisplay`, `addressFull`, `city`, `province` and more as clean, deduped rows for Google Sheets or your next node.

- Job: REALTOR.ca canada property listings scraper
- Platform: REALTOR.ca
- Workflow file: [workflows/realtor-ca-canada-property-listings-scraper.json](../workflows/realtor-ca-canada-property-listings-scraper.json) (import link: `https://scraperfinder.com/n8n/realtor-ca-canada-property-listings-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/realtor-ca-canada-property-listings-scraper/
- Actor: https://apify.com/xyrelith-data/realtor-ca-property-listings-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/realtor-ca-canada-property-listings-scraper/

## What it does

Scrape Canadian MLS property listings from REALTOR.ca by city, province, map bounds, pasted map URL, or listing ID. Returns prices, addresses, property facts, photos, agents, brokerages and open houses.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | How to target listings. |
| `location` | string | no | Toronto, Ontario | City, municipality, neighbourhood or province name (mode=search). Examples: `Toronto, Ontario`, `Vancouver`, `New Brunswick`. |
| `latitudeMin` | number | no |  | Southern edge of an explicit map bounding box (mode=search). Supply all four bounds together. |
| `latitudeMax` | number | no |  | Northern edge of an explicit map bounding box (mode=search). |
| `longitudeMin` | number | no |  | Western edge of an explicit map bounding box (mode=search). |
| `longitudeMax` | number | no |  | Eastern edge of an explicit map bounding box (mode=search). |
| `centerLatitude` | number | no |  | Latitude of a center point for a radius search (mode=search). Use with centerLongitude and radiusKm. |
| `centerLongitude` | number | no |  | Longitude of a center point for a radius search (mode=search). |
| `radiusKm` | number | no |  | Radius around the center point, in kilometres (mode=search). |
| `mapUrls` | array | no | [] | One or more realtor.ca map URLs whose bounding box and filters are kept (mode=mapUrl). |
| `listingUrls` | array | no | [] | realtor.ca listing URLs, bare property IDs, or MLS numbers (mode=listingIds). |
| `transactionType` | string | no | forSale | For-sale listings, monthly rentals, or recent sales. |

37 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "includeDetails": false,
  "sweepGaps": false,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `propertyId` | Property Id |
| `mlsNumber` | Mls Number |
| `priceDisplay` | Price Display |
| `addressFull` | Address Full |
| `city` | City |
| `province` | Province |
| `propertyType` | Property Type |
| `buildingType` | Building Type |
| `bedrooms` | Bedrooms |
| `bathrooms` | Bathrooms |
| `url` | Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/realtor-ca-canada-property-listings-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
