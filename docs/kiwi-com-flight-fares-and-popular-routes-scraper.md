# Kiwi.com Flight Fares & Popular Routes Scraper: free n8n workflow

A free n8n workflow that runs the [Kiwi.com Flight Fares & Popular Routes Scraper](https://apify.com/nimbryxo-studio/kiwi-com-flight-fares-and-popular-routes-scraper) Apify Actor and returns `originCity`, `destinationCity`, `departureDate`, `returnDate`, `price` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Kiwi.com flight fares scraper
- Platform: Kiwi.com
- Workflow file: [workflows/kiwi-com-flight-fares-and-popular-routes-scraper.json](../workflows/kiwi-com-flight-fares-and-popular-routes-scraper.json) (import link: `https://scraperfinder.com/n8n/kiwi-com-flight-fares-and-popular-routes-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/kiwi-com-flight-fares-and-popular-routes-scraper/
- Actor: https://apify.com/nimbryxo-studio/kiwi-com-flight-fares-and-popular-routes-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/kiwi-com-flight-fares-and-popular-routes-scraper/

## Watch the Short

- [Put public flight fares in one sheet](https://www.youtube.com/shorts/cRfYPHknITE)

## What it does

Scrape Kiwi.com flights: one-way, round-trip and multi-city itineraries with live fares, airlines, segments, layovers, bags, booking links, price calendars, popular routes and airport lookup. No auth, cookies or proxy required.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `tripType` | string | no | auto | Auto (default) is one-way unless returnDate is set, then round-trip. Choose oneWay or roundTrip to force it. |
| `origin` | string | no | london | Airport code, city name, or Kiwi place ID. Examples: `LTN`, `london`, `City:london_gb` (search, priceCalendar, popularRoutes, multiCity fallback). |
| `destination` | string | no | paris | Airport code, city name, or Kiwi place ID (search, priceCalendar). Use `anywhere` to search every destination. |
| `legs` | array | no | [] | For mode=multiCity: 2–8 objects like `{"origin":"london","destination":"paris","date":"2026-12-15"}`. Each leg is a separate flight. |
| `stationQuery` | string | no |  | Free-text term to search airports, cities, countries and points of interest (mode=stationLookup). |
| `travelDate` | string | no |  | Outbound departure date (YYYY-MM-DD) for search, priceCalendar and popularRoutes. When omitted, the actor uses today + 30 days. |
| `travelDateEnd` | string | no |  | Optional last date of a departure range (YYYY-MM-DD). Search requests the whole range in one call; priceCalendar returns one row per day. |
| `returnDate` | string | no |  | Return date (YYYY-MM-DD) for round-trip search and priceCalendar. For priceCalendar it sets the trip length. |
| `returnDateEnd` | string | no |  | Optional last date of a return range (YYYY-MM-DD) for round-trip search. |
| `passengers` | integer | no | 1 | Number of adult passengers (1–9). |
| `children` | integer | no | 0 | Number of child passengers (0–8). |

12 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.2:

| Field | Label |
|---|---|
| `tripType` | Trip Type |
| `originCity` | Origin City |
| `destinationCity` | Destination City |
| `departureDate` | Departure Date |
| `returnDate` | Return Date |
| `price` | Price |
| `currency` | Currency |
| `airlines` | Airlines |
| `stops` | Stops |
| `bookingUrl` | Booking Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/kiwi-com-flight-fares-and-popular-routes-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
