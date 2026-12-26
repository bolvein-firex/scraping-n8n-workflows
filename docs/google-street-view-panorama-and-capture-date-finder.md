# Google Street View Panorama & Capture Date Finder: free n8n workflow

A free n8n workflow that runs the [Google Street View Panorama & Capture Date Finder](https://apify.com/crawlyth-forge/google-street-view) Apify Actor and returns `mode`, `latitude`, `longitude`, `distanceMeters`, `streetViewUrl` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google street view panorama
- Platform: Google
- Workflow file: [workflows/google-street-view-panorama-and-capture-date-finder.json](../workflows/google-street-view-panorama-and-capture-date-finder.json) (import link: `https://scraperfinder.com/n8n/google-street-view-panorama-and-capture-date-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-street-view-panorama-and-capture-date-finder/
- Actor: https://apify.com/crawlyth-forge/google-street-view
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-street-view-panorama-and-capture-date-finder/

## What it does

Find the nearest Street View panorama for coordinates, addresses, Place IDs, routes or grid areas. Returns panorama IDs, exact coordinates, capture dates, historical capture timelines, imagery type, contributors, neighbours and ready-to-open Street View links. No API key, browser or cookies.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | coordinates | How to choose the locations to look up. Each mode reads its own input block below. Coordinates mode reads 'Coordinates', addresses reads 'Addresses', places reads 'Place IDs and… |
| `panoramaType` | string | no | official | Official Google car, trekker and scout coverage, user photo spheres, or both. 'Any' searches official first, then user, and returns the nearer panorama. |
| `language` | string | no | en | Language for street, place and address labels. Panos without a label in this language may omit the label. |
| `maxItems` | integer | no | 2 | Stop after this many panorama or no-panorama records. Route and grid runs stop as soon as this many panoramas are found. |
| `locations` | array | no | ["40.758,-73.9855"] | Latitude,longitude pairs such as 40.758,-73.9855. A Google Maps URL with coordinates is also accepted. |
| `addresses` | array | no |  | Street addresses, postcodes, landmarks or queries. Each is geocoded to coordinates before the panorama search. |
| `places` | array | no |  | Google Place IDs (ChIJ...), Google Maps place URLs, Street View URLs with a place, or free text. Place IDs are resolved through their public place page. |
| `panoramaIds` | array | no |  | Panorama IDs such as CIHM0ogKEICAgICqqPa_Kg, or full Street View URLs. Metadata, capture date and the historical capture list are fetched directly for each panorama. |
| `routeStart` | string | no |  | Starting coordinates or an address/place that is geocoded. |
| `routeEnd` | string | no |  | Ending coordinates or an address/place that is geocoded. |
| `routeWaypoints` | array | no |  | Optional ordered points between the start and end. Each is coordinates or a geocoded address. |
| `sampleIntervalMeters` | integer | no | 50 | Distance between route samples along the straight line through the given points. Smaller values find more panoramas but make more requests. |

17 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "maxSamples": 100,
  "mode": "coordinates"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `mode` | Mode |
| `panoramaId` | Panorama Id |
| `panoramaType` | Panorama Type |
| `latitude` | Latitude |
| `longitude` | Longitude |
| `distanceMeters` | Distance Meters |
| `captureDate` | Capture Date |
| `locationLabel` | Location Label |
| `locality` | Locality |
| `historyCount` | History Count |
| `streetViewUrl` | Street View Url |

The full dataset has 3 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-street-view-panorama-and-capture-date-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
