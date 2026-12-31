# Klook Activity Search & City Browser Scraper: free n8n workflow

A free n8n workflow that runs the [Klook Activity Search & City Browser Scraper](https://apify.com/crawlyth-forge/klook-activity-search-and-city-browser-scraper) Apify Actor and returns `title`, `city`, `price`, `originalPrice`, `rating` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Klook activity search scraper
- Platform: Klook
- Workflow file: [workflows/klook-activity-search-and-city-browser-scraper.json](../workflows/klook-activity-search-and-city-browser-scraper.json) (import link: `https://scraperfinder.com/n8n/klook-activity-search-and-city-browser-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/klook-activity-search-and-city-browser-scraper/
- Actor: https://apify.com/crawlyth-forge/klook-activity-search-and-city-browser-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/klook-activity-search-and-city-browser-scraper/

## What it does

Browse Klook tours and activities by city, search by keyword, or enrich specific activity pages. Get native-currency pricing, discounts, ratings, review counts, bookings, location, images and sold-out status with keyword, price, rating, sort and pagination controls.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchActivities | Choose what to scrape. |
| `city` | string | no |  | City or destination to browse (mode=byCity). A Klook destination URL also works, for example Tokyo or `https://www.klook.com/en-US/destination/c28-tokyo/1-things-to-do/.` |
| `searchQuery` | string | no |  | Keyword to search across Klook (mode=searchActivities), for example snorkeling or food tour. |
| `startUrls` | array | no | [] | Klook activity page URLs to enrich (mode=byActivityUrls). |
| `sortBy` | string | no | most_relevant | Order of the results returned by Klook. |
| `minRating` | number | no |  | Keep only activities rated at or above this value (0 to 5). Activities without a rating are excluded when this is set. |
| `minPrice` | number | no |  | Keep only activities whose displayed selling price is at or above this amount. Use the same currency Klook shows in the output `currency` field. |
| `maxPrice` | number | no |  | Keep only activities whose displayed selling price is at or below this amount. |
| `maxItems` | integer | no | 50 | Maximum number of activities to return. Klook exposes at most 1,000 results per query. |
| `maxPages` | integer | no | 50 | Maximum search pages to walk (20 activities per page). Usually leave at 50. |

Starter input (edit it in **Configure input**):

```json
{
  "city": "Tokyo",
  "searchQuery": "Tokyo",
  "maxItems": 25,
  "maxPages": 1,
  "mode": "searchActivities"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `activityId` | Activity Id |
| `title` | Title |
| `city` | City |
| `category` | Category |
| `price` | Price |
| `currency` | Currency |
| `originalPrice` | Original Price |
| `rating` | Rating |
| `reviewCount` | Review Count |
| `bookedCount` | Booked Count |
| `isSoldOut` | Is Sold Out |
| `url` | Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/klook-activity-search-and-city-browser-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
