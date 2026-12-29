# EstateSales.net Estate & Moving Sale Listings Scraper: free n8n workflow

A free n8n workflow that runs the [EstateSales.net Estate & Moving Sale Listings Scraper](https://apify.com/vexaloom-labs/estatesales-net-estate-and-moving-sale-listings) Apify Actor and returns `title`, `saleTypeName`, `startDate`, `endDate`, `city` and more as clean, deduped rows for Google Sheets or your next node.

- Job: EstateSales.net estate scraper
- Platform: EstateSales.net
- Workflow file: [workflows/estatesales-net-estate-and-moving-sale-listings-scraper.json](../workflows/estatesales-net-estate-and-moving-sale-listings-scraper.json) (import link: `https://scraperfinder.com/n8n/estatesales-net-estate-and-moving-sale-listings-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/estatesales-net-estate-and-moving-sale-listings-scraper/
- Actor: https://apify.com/vexaloom-labs/estatesales-net-estate-and-moving-sale-listings
- Agent skill for the same Actor: https://scraperfinder.com/skills/estatesales-net-estate-and-moving-sale-listings-scraper/

## Watch the Short

- [Your local estate sale list in one sheet](https://www.youtube.com/shorts/l3UPeKSk00Y)

## What it does

Scrape EstateSales.net estate and moving sales across the US. Search by state, city, ZIP, radius or keyword; get dates, descriptions, galleries, company contacts and revealed addresses with monitor alerts.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search for sales, fetch nationally featured sales, or look up exact sale links. |
| `searchTerm` | string | no |  | Free-text search over sale titles and descriptions, e.g. 'mid century', 'jewelry', 'tools'. Combine with a location or leave location empty to search nationwide. |
| `state` | string | no | ALL | Two-letter state code, or "All US states" for a nationwide list. City, ZIP, coordinates, and keyword can narrow it further. |
| `states` | array | no | [] | Fetch several states in one run. Add two-letter codes; when set, this list is used instead of the single state above. Useful for a multi-state sweep. |
| `city` | string | no |  | City name within the chosen state, e.g. Dallas or Los Angeles. Leave blank to search the whole state. |
| `zipCode` | string | no |  | 5-digit US ZIP. Works on its own, or with a city to measure distance from that ZIP. |
| `zipCodes` | array | no | [] | Fetch several ZIP codes in one run. Add more 5-digit ZIPs here. |
| `latitude` | number | no |  | Map latitude for a radius search, e.g. 32.7767. Use together with longitude. |
| `longitude` | number | no |  | Map longitude for a radius search, e.g. -96.7970. Use together with latitude. |
| `radiusMiles` | integer | no | 0 | How far around the map point, ZIP, or city to search. 0 means exact location matching (no radius). |
| `featuredScope` | string | no | thisWeek | Only sales featured this week, or every sale that has ever been nationally featured. |
| `saleType` | string | no | all | Filter to one of EstateSales.net's real sale-type categories. |

14 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "state": "CA",
  "city": "Los Angeles",
  "maxItems": 25,
  "fetchDetails": false,
  "includePictures": false,
  "proxyConfiguration": {
    "useApifyProxy": false
  },
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `title` | Title |
| `saleTypeName` | Sale Type Name |
| `startDate` | Start Date |
| `endDate` | End Date |
| `city` | City |
| `state` | State |
| `distanceMiles` | Distance Miles |
| `sellerName` | Seller Name |
| `photoCount` | Photo Count |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/estatesales-net-estate-and-moving-sale-listings-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
