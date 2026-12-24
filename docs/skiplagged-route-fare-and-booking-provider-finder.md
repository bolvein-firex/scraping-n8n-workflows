# Skiplagged Route Fare & Booking Provider Finder: free n8n workflow

A free n8n workflow that runs the [Skiplagged Route Fare & Booking Provider Finder](https://apify.com/nimbryxo-studio/skiplagged-route-fare-and-booking-provider-finder) Apify Actor and returns `originAirport`, `destinationAirport`, `departureTime`, `price`, `minRoundTripPrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Skiplagged route fare
- Platform: Skiplagged
- Workflow file: [workflows/skiplagged-route-fare-and-booking-provider-finder.json](../workflows/skiplagged-route-fare-and-booking-provider-finder.json) (import link: `https://scraperfinder.com/n8n/skiplagged-route-fare-and-booking-provider-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/skiplagged-route-fare-and-booking-provider-finder/
- Actor: https://apify.com/nimbryxo-studio/skiplagged-route-fare-and-booking-provider-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/skiplagged-route-fare-and-booking-provider-finder/

## Watch the Short

- [Put flight fares in one sheet](https://www.youtube.com/shorts/bDwdFhoy6lQ)

## What it does

Search Skiplagged flight fares for one route, a batch of routes, pasted search URLs, or a flexible-date calendar. Returns price, airlines, flight numbers, layovers, hidden-city flags and booking providers for each itinerary.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. `search` uses one origin/destination, `byRoutes` reads the routes array, `byUrls` parses pasted Skiplagged URLs, and `calendar` returns a flexible-date price… |
| `origin` | string | no | NYC | Origin airport/metro code (`JFK`, `NYC`), Skiplagged city slug (`new-york`, `tokyo`, `dubai-emirate`) or city name (`New York`). Mode=search and mode=calendar. |
| `destination` | string | no | LON | Destination airport/metro code (`LHR`, `LON`), Skiplagged city slug (`tokyo`, `dubai-emirate`) or city name (`London`). |
| `departDate` | string | no |  | Departure date as `YYYY-MM-DD`. Leave blank to use six weeks from today. Past dates advance to a future month, and a past round-trip gap is preserved. |
| `returnDate` | string | no |  | Return date as `YYYY-MM-DD` for a round-trip search. Leave blank for one-way. |
| `originAirports` | array | no | [] | Optional exact airports to search instead of `origin`, e.g. `["JFK", "EWR"]`. When set, these override the single origin value (mode=search, byRoutes). |
| `destinationAirports` | array | no | [] | Optional exact airports to search instead of `destination`, e.g. `["LHR", "LGW"]`. When set, these override the single destination value (mode=search, byRoutes). |
| `includeNearbyAirports` | boolean | no | false | Also search airports near the origin and destination (e.g. HPN and ISP around New York). Ignored when an airport list is set (mode=search, byRoutes, byUrls). |
| `expandAirports` | boolean | no | false | Skiplagged returns at most about 300 itineraries per leg. When on, the actor also searches each airport of the smaller side of a metro route (e.g. |
| `routes` | array | no | [] | Batch of routes, one object per route: `{"origin":"NYC","destination":"LON","departDate":"2026-09-01","returnDate":"2026-09-08"}`. |
| `startUrls` | array | no | [] | Skiplagged flight-search URLs, e.g. `https://skiplagged.com/flights/NYC/LON/2026-09-01/2026-09-08`, `https://skiplagged.com/flights/LON/dubai-emirate/2026-09-17` or… |
| `tripType` | string | no | auto | One-way, round-trip, or auto-detect from whether a return date is present. |

23 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "calendarDays": 7,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `originAirport` | Origin Airport |
| `destinationAirport` | Destination Airport |
| `departureTime` | Departure Time |
| `arrivalTime` | Arrival Time |
| `airlines` | Airlines |
| `stops` | Stops |
| `hiddenCity` | Hidden City |
| `virtualInterline` | Virtual Interline |
| `price` | Price |
| `minRoundTripPrice` | Min Round Trip Price |
| `currency` | Currency |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/skiplagged-route-fare-and-booking-provider-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
