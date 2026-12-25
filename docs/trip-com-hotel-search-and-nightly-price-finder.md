# Trip.com Hotel Search & Nightly Price Finder: free n8n workflow

A free n8n workflow that runs the [Trip.com Hotel Search & Nightly Price Finder](https://apify.com/dataspryva/trip-com-hotel-search-and-nightly-price-finder) Apify Actor and returns `name`, `address`, `starRating`, `rating`, `pricePerNight` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Trip.com hotel search
- Platform: Trip.com
- Workflow file: [workflows/trip-com-hotel-search-and-nightly-price-finder.json](../workflows/trip-com-hotel-search-and-nightly-price-finder.json) (import link: `https://scraperfinder.com/n8n/trip-com-hotel-search-and-nightly-price-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/trip-com-hotel-search-and-nightly-price-finder/
- Actor: https://apify.com/dataspryva/trip-com-hotel-search-and-nightly-price-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/trip-com-hotel-search-and-nightly-price-finder/

## Watch the Short

- [Compare hotel rates for the same stay](https://www.youtube.com/shorts/L7Fxc14pbkU)

## What it does

Scrape Trip.com hotels by city and stay dates, or by hotel ID, with nightly prices, star class, guest scores, amenities and booking links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | searchHotels | Choose 'Search hotels' to browse a city, or 'Hotel details by ID' to fetch specific properties. |
| `cityName` | string | no | London | City to search, e.g. London, Paris, Tokyo, Bangkok, Dubai. Country names also work: 'Paris, France'. |
| `cityId` | integer | no |  | Exact Trip.com geo code, if you already know it (London = 338). Overrides the city name. |
| `checkIn` | string | no |  | YYYY-MM-DD. Leave blank for tomorrow. |
| `checkOut` | string | no |  | YYYY-MM-DD. Leave blank for the night after check-in. |
| `adults` | integer | no | 2 | Number of adults per room (1-8). |
| `rooms` | integer | no | 1 | Number of rooms (1-5). |
| `minStars` | integer | no |  | Lowest official star class to include (1-5). |
| `maxStars` | integer | no |  | Highest official star class to include (1-5). |
| `minRating` | number | no |  | Trip.com guest score on a 0-10 scale, e.g. 8 for 'Very good'. |
| `maxPrice` | number | no |  | Highest nightly room price in the selected currency, before taxes. |
| `breakfastIncluded` | boolean | no | false | Only return rooms whose rate includes breakfast. |

9 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `name` | Name |
| `address` | Address |
| `starRating` | Star Rating |
| `rating` | Rating |
| `pricePerNight` | Price Per Night |
| `currency` | Currency |
| `url` | Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/trip-com-hotel-search-and-nightly-price-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
