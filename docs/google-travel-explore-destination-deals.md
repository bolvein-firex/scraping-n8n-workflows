# Google Travel Explore Destination Deals: free n8n workflow

A free n8n workflow that runs the [Google Travel Explore Destination Deals](https://apify.com/xyrelith-data/google-travel-explore) Apify Actor and returns `originCode`, `destinationName`, `country`, `region`, `price` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google travel explore destination deals
- Platform: Google
- Workflow file: [workflows/google-travel-explore-destination-deals.json](../workflows/google-travel-explore-destination-deals.json) (import link: `https://scraperfinder.com/n8n/google-travel-explore-destination-deals.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-travel-explore-destination-deals/
- Actor: https://apify.com/xyrelith-data/google-travel-explore
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-travel-explore-destination-deals/

## What it does

Find the cheapest flight deals to every destination Google Travel Explore suggests from your origin. Get dates, prices, airlines, stops, duration, airports, regions and map-ready coordinates in one row per destination.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `origins` | array | yes | ["JFK"] | Airport codes or city names to explore from, e.g. JFK, LHR, New York. One entry per origin; each origin gets its own destination set. |
| `destination` | string | no |  | Optional. Limit Explore to a place, country or region, e.g. Europe, Mexico, Caribbean, London. Leave empty to see everywhere Google suggests. |
| `tripType` | string | no | round_trip | Round trip prices include the return leg; one way prices the outbound only. |
| `dateWindow` | string | no | flexible | Flexible uses Google's cheapest trips over the next six months. Weekend, month and specific dates use your chosen window. |
| `month` | string | no | 1 | Used when the travel window is a chosen month. If the month has passed this year, the next occurrence is used. |
| `departureDate` | string | no |  | Used when the travel window is specific dates. Format YYYY-MM-DD. |
| `returnDate` | string | no |  | Used for round trips on specific dates. Format YYYY-MM-DD. |
| `adults` | integer | no | 1 | Adults aged 12 and over (1-9 total travellers). |
| `children` | integer | no | 0 | Children aged 2-11 (0-8). |
| `infants` | integer | no | 0 | Infants under 2 travelling on an adult lap (0-8, at most one per adult). |
| `infantsInSeat` | integer | no | 0 | Infants under 2 travelling in their own seat (0-8). |
| `cabinClass` | string | no | economy | Cabin to price. |

12 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "includeUnpricedDestinations": false,
  "origins": [
    "JFK"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 0.1.13:

| Field | Label |
|---|---|
| `originCode` | Origin Code |
| `destinationName` | Destination Name |
| `country` | Country |
| `region` | Region |
| `price` | Price |
| `currency` | Currency |
| `departureDate` | Departure Date |
| `returnDate` | Return Date |
| `tripLengthDays` | Trip Length Days |
| `airlineName` | Airline Name |
| `flightNumber` | Flight Number |
| `stops` | Stops |
| `durationMinutes` | Duration Minutes |
| `destinationAirportCode` | Destination Airport Code |
| `flightUrl` | Flight Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-travel-explore-destination-deals.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
