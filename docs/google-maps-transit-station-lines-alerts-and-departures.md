# Google Maps Transit Station Lines, Alerts & Departures: free n8n workflow

A free n8n workflow that runs the [Google Maps Transit Station Lines, Alerts & Departures](https://apify.com/crawlyth-forge/google-maps-transit-stations) Apify Actor and returns `stationName`, `address`, `agencyName`, `lineNames`, `wheelchairAccessibleEntrance` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google Maps transit station lines, alerts
- Platform: Google Maps
- Workflow file: [workflows/google-maps-transit-station-lines-alerts-and-departures.json](../workflows/google-maps-transit-station-lines-alerts-and-departures.json) (import link: `https://scraperfinder.com/n8n/google-maps-transit-station-lines-alerts-and-departures.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-maps-transit-station-lines-alerts-and-departures/
- Actor: https://apify.com/crawlyth-forge/google-maps-transit-stations
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-maps-transit-station-lines-alerts-and-departures/

## What it does

Export Google Maps transit stations by city and transit type, station name, or Maps URL/ID. Returns coordinates, address, agency, serving lines, accessibility, service alerts and live departures where published.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchStations | What to collect. searchStations finds stations in a city; stationNames and stationUrls read named stations; departures returns the departure board; monitorAlerts returns only… |
| `city` | string | no | New York | City, district or area to search, e.g. `New York`, `London`, `Berlin Mitte`. Used by mode=searchStations, and as a fallback in departures/monitorAlerts when no station names or… |
| `transitTypes` | array | no | ["subway"] | Transit types to search for (mode=searchStations, and the fallback in departures/monitorAlerts). Each selected type is searched in the city. |
| `stationNames` | array | no | [] | Station names to look up (mode=stationNames, departures, monitorAlerts), e.g. `Times Sq-42 St`, `Oxford Circus`, `Alexanderplatz`. Add a city inside the name when it is ambiguous. |
| `stationUrls` | array | no | [] | Google Maps place URLs (including share links), `ChIJ...` place IDs, or `0x...:0x...` feature IDs (mode=stationUrls, departures, monitorAlerts). |
| `includeDepartures` | boolean | no | false | Attach the upcoming departures Google publishes for each station to its station record (mode=searchStations, stationNames, stationUrls). |
| `maxDeparturesPerLine` | integer | no | 3 | Maximum upcoming departures kept per line in a station record and returned per line in the departures mode. |
| `maxLinesPerStation` | integer | no | 100 | Maximum line entries kept per station. Large rail terminals can list hundreds of train numbers; raise this only when you need the full list. |
| `includeLineColors` | boolean | no | true | Resolve each line badge colour (hex) from Google's public line icon. Adds one cached request per unique line icon. |
| `includeClearedAlerts` | boolean | no | true | In mode=monitorAlerts, also emit a row when an alert present in the previous run is no longer shown. |
| `monitorStateKey` | string | no | default | Separate saved alert state for mode=monitorAlerts, so different tasks can monitor the same station independently. Keep the same value on every scheduled run. |
| `maxItems` | integer | no | 50 | Hard cap on emitted dataset rows: stations in station modes, departure rows in departures mode, change rows in monitorAlerts mode. |

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "searchStations"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.6:

| Field | Label |
|---|---|
| `stationName` | Station Name |
| `transitType` | Transit Type |
| `address` | Address |
| `agencyName` | Agency Name |
| `lineNames` | Line Names |
| `wheelchairAccessibleEntrance` | Wheelchair Accessible Entrance |
| `alertCount` | Alert Count |
| `departureCount` | Departure Count |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-maps-transit-station-lines-alerts-and-departures.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
