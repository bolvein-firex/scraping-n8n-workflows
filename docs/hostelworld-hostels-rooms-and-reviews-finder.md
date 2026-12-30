# Hostelworld Hostels, Rooms & Reviews Finder: free n8n workflow

A free n8n workflow that runs the [Hostelworld Hostels, Rooms & Reviews Finder](https://apify.com/xyrelith-data/hostelworld-property-ratings-and-price-finder) Apify Actor and returns `name`, `rating`, `pricePerNight`, `city`, `reviewDate` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Hostelworld hostels, rooms
- Platform: Hostelworld
- Workflow file: [workflows/hostelworld-hostels-rooms-and-reviews-finder.json](../workflows/hostelworld-hostels-rooms-and-reviews-finder.json) (import link: `https://scraperfinder.com/n8n/hostelworld-hostels-rooms-and-reviews-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/hostelworld-hostels-rooms-and-reviews-finder/
- Actor: https://apify.com/xyrelith-data/hostelworld-property-ratings-and-price-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/hostelworld-hostels-rooms-and-reviews-finder/

## What it does

Scrape Hostelworld city listings, full property profiles, dated dorm and private prices, room rate plans and all-language reviews. Filter by type, rating, price, distance and cancellation, with currency and language selection.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect: city search, pasted URLs/IDs, a country city index, dated availability, room rate plans, or reviews. |
| `searchQueries` | array | no | [] | City or destination names for search, availability, rooms and reviews. Example: London, Paris, Bangkok. |
| `countries` | array | no | [] | Country names for topCities, or to expand a search when no city is given. Example: England, Thailand, Portugal. |
| `propertyUrls` | array | no | [] | Hostelworld property, city or search URLs. Property URLs and IDs take priority over city queries in availability, rooms and reviews. |
| `propertyIds` | array | no | [] | Numeric Hostelworld property IDs, for example 88047. |
| `dateFrom` | string | no |  | Check-in date in YYYY-MM-DD format. Required for room rows; optional for dated prices elsewhere. |
| `dateTo` | string | no |  | Check-out date in YYYY-MM-DD format. Nights are derived; maximum stay is 30 nights. |
| `daysAhead` | integer | no |  | Alternative to dateFrom for schedules: check in this many days from today. |
| `numNights` | integer | no | 2 | Stay length when only dateFrom or daysAhead is set. |
| `guests` | integer | no | 2 | Party size used for availability and room prices. |
| `currency` | string | no | EUR | Currency for every price field. Property-native price ranges are also returned in propertyPrices. |
| `language` | string | no | en | Language requested from Hostelworld for descriptions and labels. |

18 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "London"
  ],
  "includeDetails": false,
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `name` | Name |
| `rating` | Rating |
| `pricePerNight` | Price Per Night |
| `currencyCode` | Currency Code |
| `city` | City |
| `country` | Country |
| `checkInDate` | Check In Date |
| `roomName` | Room Name |
| `reviewDate` | Review Date |
| `hostelworldUrl` | Hostelworld Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/hostelworld-hostels-rooms-and-reviews-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
