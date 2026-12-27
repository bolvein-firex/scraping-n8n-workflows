# Google Flights Fares with Airline Seat Map & Pitch Data: free n8n workflow

A free n8n workflow that runs the [Google Flights Fares with Airline Seat Map & Pitch Data](https://apify.com/vexaloom-labs/google-flights-fare-and-itinerary-filter-scraper) Apify Actor and returns `source`, `price`, `airline`, `airlineName`, `pitch` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google Flights fares
- Platform: Google Flights
- Workflow file: [workflows/google-flights-fare-and-itinerary-filter-scraper.json](../workflows/google-flights-fare-and-itinerary-filter-scraper.json) (import link: `https://scraperfinder.com/n8n/google-flights-fare-and-itinerary-filter-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-flights-fare-and-itinerary-filter-scraper/
- Actor: https://apify.com/vexaloom-labs/google-flights-fare-and-itinerary-filter-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-flights-fare-and-itinerary-filter-scraper/

## Watch the Short

- [Compare flight fares before Monday's booking brief](https://www.youtube.com/shorts/ntNLhXTe4VE)

## What it does

Search Google Flights fares by route and date with stops, airline, cabin and price filters, flight numbers, layovers and CO2, and add AeroLOPA seat map data with seat pitch, width, recline and per-seat ratings by airline and aircraft.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Google Flights: `search` or `calendar`. Seat-map sources: `byAirline`, `byAircraft`, or `byVariant`. |
| `source` | string | no | google_flights | Which public data source to use: Google Flights fares/calendars, AeroLOPA seat-map cabin facts, or SeatMaps.com seat maps with pitch, width and recline. |
| `originAirport` | string | no | JFK | Three-letter IATA airport or city code, e.g. JFK, LHR, NYC. One code per search; use `searches` for alternate airports. |
| `destinationAirport` | string | no | LHR | Three-letter IATA airport or city code, e.g. LHR, HND, LON. One code per search; use `searches` for alternate airports. |
| `outboundDate` | string | no |  | Departure date in YYYY-MM-DD format. Leave empty to use 30 days from today (UTC); a date in the past is moved to 30 days from today and logged. |
| `returnDate` | string | no |  | Return date in YYYY-MM-DD format. Leave empty for a one-way search. |
| `adults` | integer | no | 1 | Travellers aged 12 and over (1-9). |
| `children` | integer | no | 0 | Travellers aged 2-11 (0-8). |
| `infants` | integer | no | 0 | Infants under 2 travelling on an adult lap (0-8). Cannot exceed the number of adults. |
| `infantsInSeat` | integer | no | 0 | Infants under 2 travelling in their own seat (0-8). |
| `cabinClass` | string | no | economy | Cabin to search. |
| `currency` | string | no | USD | Currency for every price. |

30 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxResults": 25,
  "includePriceInsights": false,
  "priceGraphDays": 1,
  "mode": "search",
  "maxItems": 50
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxResults` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.2.1:

| Field | Label |
|---|---|
| `source` | Source |
| `price` | Price |
| `airline` | Airline |
| `airlineName` | Airline Name |
| `aircraftType` | Aircraft Type |
| `pitch` | Pitch |
| `departureAirport` | Departure Airport |
| `arrivalAirport` | Arrival Airport |
| `stops` | Stops |
| `bookingUrl` | Booking Url |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-flights-fare-and-itinerary-filter-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
