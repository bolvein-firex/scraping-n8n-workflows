# Zillow Upcoming Open House Finder by City or ZIP: free n8n workflow

A free n8n workflow that runs the [Zillow Upcoming Open House Finder by City or ZIP](https://apify.com/nimbryxo-studio/zillow-upcoming-open-house-finder-by-city-or-zip) Apify Actor and returns `startDateTime`, `endDateTime`, `address`, `city`, `price` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Zillow upcoming open house
- Platform: Zillow
- Workflow file: [workflows/zillow-upcoming-open-house-finder-by-city-or-zip.json](../workflows/zillow-upcoming-open-house-finder-by-city-or-zip.json) (import link: `https://scraperfinder.com/n8n/zillow-upcoming-open-house-finder-by-city-or-zip.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/zillow-upcoming-open-house-finder-by-city-or-zip/
- Actor: https://apify.com/nimbryxo-studio/zillow-upcoming-open-house-finder-by-city-or-zip
- Agent skill for the same Actor: https://scraperfinder.com/skills/zillow-upcoming-open-house-finder-by-city-or-zip/

## Watch the Short

- [Put weekend open houses in one sheet](https://www.youtube.com/shorts/tAyaRqw55ow)

## What it does

Find upcoming Zillow open houses by city, ZIP, or search URL. Returns one row per showing with date, start/end time, type, property price and specs, agent/broker, MLS, photos and a direct listing link.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `locations` | array | no |  | US locations to search, one per line: a city ("Austin, TX"), ZIP code ("78704"), or neighborhood ("Hyde Park, Austin, TX"). |
| `startUrls` | array | no |  | Zillow search or open-house URLs to scrape instead of, or in addition to, locations. Legacy open-house paths are converted to the filtered 1_open path and the open-house filter is… |
| `minPrice` | integer | no |  | Lower bound on the listing price. Leave blank for no minimum. |
| `maxPrice` | integer | no |  | Upper bound on the listing price. Leave blank for no maximum. |
| `bedsMin` | number | no |  | Only include properties with at least this many bedrooms. Leave blank for no minimum. |
| `bedsMax` | number | no |  | Only include properties with at most this many bedrooms. Leave blank for no maximum. |
| `bathsMin` | number | no |  | Only include properties with at least this many bathrooms (decimals allowed, e.g. 1.5). Leave blank for no minimum. |
| `homeTypes` | array | no |  | Limit results to specific property types. Leave empty for all types. |
| `dateFilter` | string | no | any | Show only showings in this window. Choose Custom range to use the date fields below. Zillow has no verified server-side date filter, so this is applied to the exact showing dates… |
| `dateFrom` | string | no |  | Include only showings on or after this date. Used when the date filter is Custom range (or when no preset is selected). |
| `dateTo` | string | no |  | Include only showings on or before this date. Used when the date filter is Custom range (or when no preset is selected). |
| `includeDetails` | boolean | no | true | Open each listing's detail page for agent/broker, photos, description, year built, lot, HOA, and MLS. |

4 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "locations": [
    "Austin, TX"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `startDateTime` | Start |
| `endDateTime` | End |
| `address` | Address |
| `city` | City |
| `state` | State |
| `zipCode` | ZIP |
| `price` | Price $ |
| `beds` | Beds |
| `baths` | Baths |
| `sqft` | Sq Ft |
| `homeType` | Type |
| `agentName` | Agent |
| `openHouseType` | Showing type |

The full dataset has 31 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `zpid` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/zillow-upcoming-open-house-finder-by-city-or-zip.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
