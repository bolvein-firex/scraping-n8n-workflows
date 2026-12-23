# Expedia Hotel Rate & Guest Rating Finder: free n8n workflow

A free n8n workflow that runs the [Expedia Hotel Rate & Guest Rating Finder](https://apify.com/dataspryva/expedia-hotel-rate-and-guest-rating-finder) Apify Actor and returns `name`, `starRating`, `guestRating`, `guestReviewCount`, `pricePerNight` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Expedia hotel rate
- Platform: Expedia
- Workflow file: [workflows/expedia-hotel-rate-and-guest-rating-finder.json](../workflows/expedia-hotel-rate-and-guest-rating-finder.json) (import link: `https://scraperfinder.com/n8n/expedia-hotel-rate-and-guest-rating-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/expedia-hotel-rate-and-guest-rating-finder/
- Actor: https://apify.com/dataspryva/expedia-hotel-rate-and-guest-rating-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/expedia-hotel-rate-and-guest-rating-finder/

## Watch the Short

- [Compare hotel rates and ratings in one sheet](https://www.youtube.com/shorts/SR9749Rg_YE)

## What it does

Search Expedia hotels by destination or URL for live nightly and total rates, exact star class, guest ratings, review counts, address, amenities, optional guest reviews, and room rates with cancellation policies.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search by destination, or scrape Expedia hotel and search URLs/IDs. |
| `destination` | string | no |  | City, area, landmark, airport, or hotel name to search (mode=search). Examples: New York, London, Tokyo, Times Square. |
| `destinationId` | string | no |  | Optional Expedia region ID to skip destination lookup (mode=search). Use only if you already know the region ID. |
| `startUrls` | array | no | [] | Expedia hotel pages, Hotel-Search links, share links, or bare hotel IDs such as h17117062 or 17117062 (mode=urls). |
| `checkIn` | string | no |  | YYYY-MM-DD. Leave empty to use 30 days from today. |
| `checkOut` | string | no |  | YYYY-MM-DD. Leave empty to use 2 nights after check-in. |
| `adults` | integer | no | 2 | Adult guests per room (1-14). |
| `childrenAges` | array | no | [] | One age (0-17) per child. Leave empty for no children. |
| `rooms` | integer | no | 1 | Number of rooms (1-8). |
| `maxItems` | integer | no | 20 | Hard cap on hotel records (1-1000). Expedia returns up to 500 per request; larger caps use nextSubSet pagination. |
| `sortBy` | string | no | recommended | Order of the hotel search results. |
| `starRatings` | array | no | [] | Only these star classes (1-5). Leave empty for all stars. |

13 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "destination": "New York",
  "maxItems": 25,
  "includePropertyDetails": false,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `name` | Hotel |
| `starRating` | Stars |
| `guestRating` | Guest rating |
| `guestReviewCount` | Reviews |
| `pricePerNight` | Per night |
| `priceTotal` | Total |
| `priceCurrency` | Currency |
| `neighborhood` | Area |
| `url` | URL |
| `dataSource` | Data Source |
| `reviewSummary` | Review Summary |

The full dataset has 43 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/expedia-hotel-rate-and-guest-rating-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
