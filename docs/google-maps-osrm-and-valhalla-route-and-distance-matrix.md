# Google Maps, OSRM & Valhalla Route and Distance Matrix: free n8n workflow

A free n8n workflow that runs the [Google Maps, OSRM & Valhalla Route and Distance Matrix](https://apify.com/vexaloom-labs/google-maps-route-and-distance-matrix-scraper) Apify Actor and returns `source`, `origin`, `destination`, `originResolved`, `destinationResolved` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google maps, OSRM
- Platform: Google Maps
- Workflow file: [workflows/google-maps-osrm-and-valhalla-route-and-distance-matrix.json](../workflows/google-maps-osrm-and-valhalla-route-and-distance-matrix.json) (import link: `https://scraperfinder.com/n8n/google-maps-osrm-and-valhalla-route-and-distance-matrix.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-maps-osrm-and-valhalla-route-and-distance-matrix/
- Actor: https://apify.com/vexaloom-labs/google-maps-route-and-distance-matrix-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-maps-osrm-and-valhalla-route-and-distance-matrix/

## Watch the Short

- [Find the longest drives in your itinerary](https://www.youtube.com/shorts/RIsJYkdxViY)

## What it does

Get driving, walking, cycling and transit directions for multi-stop trips with route alternatives, turn-by-turn steps, traffic, transit fares, distance matrices, nearest-road snapping, isochrones and route optimization from Google Maps plus OSRM and Valhalla — no API key.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Routing engine: Auto picks Google Maps for place names/Google links and the matching engine for OSRM/Valhalla URLs or legacy coordinate inputs. |
| `mode` | string | no | route | What to scrape: one route (with optional waypoints), a distance matrix, directions/API URLs, nearest-road snapping, an isochrone polygon or an optimized multi-stop order. |
| `stops` | array | no |  | Ordered locations. Route/optimize need 2–10 stops (first is origin, last is destination, middle stops become waypoints). |
| `origins` | array | no |  | Starting locations for matrix mode. Each origin is paired with every destination below. Google Maps accepts place names or coordinates; OSRM and Valhalla require lat,lon strings. |
| `destinations` | array | no |  | Ending locations for matrix mode. Each destination is paired with every origin above. Google Maps accepts place names or coordinates; OSRM and Valhalla require lat,lon strings. |
| `directionsUrls` | array | no |  | Google Maps directions links (Google source) or OSRM API URLs (OSRM source) for URLs mode. Canonical /maps/dir/ links, short share links and OSRM route/table/nearest/trip URLs are… |
| `maxPairs` | integer | no | 100 | Maximum number of origin × destination pairs to request in matrix mode. Pairs beyond this cap are left out. |
| `travelMode` | string | no | driving | How to travel between stops. Google Maps supports driving, walking, bicycling and transit; OSRM supports driving, bicycling and walking; Valhalla supports driving, bicycling and… |
| `avoidTolls` | boolean | no | false | Driving only — ask the routing engine to avoid toll roads. If no toll-free route exists, the result may still use a toll road and is marked with avoidanceUnmet. |
| `avoidHighways` | boolean | no | false | Driving only — ask the routing engine to avoid highways and motorways. OSRM excludes motorways; Valhalla prefers non-highway roads. |
| `avoidFerries` | boolean | no | false | Prefer routes without ferry crossings across all engines. If every route uses a ferry, the result is still returned and marked with avoidanceUnmet when known. |
| `departureTime` | string | no |  | Optional ISO 8601 departure time as local time at the origin, for example 2026-06-16T10:30:00. |

11 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "stops": [
    "Times Square, New York, NY",
    "Central Park, New York, NY"
  ],
  "origins": [
    "Times Square, New York, NY",
    "Grand Central Terminal, New York, NY"
  ],
  "destinations": [
    "Central Park, New York, NY",
    "Brooklyn Bridge, New York, NY",
    "JFK Airport, New York, NY"
  ],
  "maxAlternatives": 1,
  "maxItems": 25,
  "includeSteps": false
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.4:

| Field | Label |
|---|---|
| `source` | Source |
| `origin` | Origin |
| `destination` | Destination |
| `originResolved` | Origin Resolved |
| `destinationResolved` | Destination Resolved |
| `routeName` | Route Name |
| `routeIndex` | Route Index |
| `isRecommended` | Is Recommended |
| `travelMode` | Travel Mode |
| `profile` | Profile |
| `distance` | Distance |
| `distanceMeters` | Distance Meters |
| `duration` | Duration |
| `durationSeconds` | Duration Seconds |
| `durationInTraffic` | Duration In Traffic |
| `typicalDuration` | Typical Duration |
| `noTrafficDuration` | No Traffic Duration |
| `trafficRange` | Traffic Range |
| `trafficCondition` | Traffic Condition |
| `departureTime` | Departure Time |
| `arrivalTime` | Arrival Time |
| `fare` | Fare |
| `availableModes` | Available Modes |
| `googleMapsUrl` | Google Maps Url |
| `steps` | Steps |
| `notes` | Notes |

The full dataset has 21 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-maps-osrm-and-valhalla-route-and-distance-matrix.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
