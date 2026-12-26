# Google Earth Location Coordinate Finder: free n8n workflow

A free n8n workflow that runs the [Google Earth Location Coordinate Finder](https://apify.com/nimbryxo-studio/google-earth-location-coordinate-finder) Apify Actor and returns `place_name`, `google_place_id`, `latitude`, `longitude`, `elevation_meters` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google earth location coordinate
- Platform: Google
- Workflow file: [workflows/google-earth-location-coordinate-finder.json](../workflows/google-earth-location-coordinate-finder.json) (import link: `https://scraperfinder.com/n8n/google-earth-location-coordinate-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-earth-location-coordinate-finder/
- Actor: https://apify.com/nimbryxo-studio/google-earth-location-coordinate-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-earth-location-coordinate-finder/

## What it does

Resolve place names, addresses, coordinates and public Google Earth URLs into precise coordinates, place IDs, terrain elevation, addresses, place-card details and KML. Multiple matches, locales, regional search and URL lookup. No API key.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Choose whether to search by text or resolve Google Earth URLs. (mode=search / mode=byUrls) |
| `searchQueries` | array | no |  | Place names, addresses, postal codes or coordinate strings to search on Google Earth. (mode=search) Each query returns one result by default; raise 'Results per query' to collect… |
| `startUrls` | array | no |  | Public earth.google.com/web URLs to resolve. A URL can contain a search text, a resolved view with coordinates and a data token, or both. |
| `maxItems` | integer | no | 100 | Global cap on the number of location records saved across all queries or URLs. |
| `maxResultsPerQuery` | integer | no | 1 | How many Google Earth matches to save for each search query. The default of 1 keeps the exact-name match. |
| `language` | string | no | en | Language used for place names, descriptions and details returned by Google Earth. |
| `searchArea` | object | no |  | Optional north/south/east/west bounding box that biases Google Earth's ranking toward a region. Leave it unset to search worldwide. |
| `includeAddress` | boolean | no | true | Add a street address when Google's suggestion results identify the same place unambiguously. Adds one lightweight request per query. |
| `includeElevation` | boolean | no | true | Add terrain elevation in metres above sea level for every resolved coordinate, using Google Earth's public elevation service. |
| `includeKml` | boolean | no | false | Add a ready-to-import KML Placemark string to every record. Useful for opening the results in Google Earth, QGIS or other GIS tools. |

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "Eiffel Tower"
  ],
  "maxItems": 25,
  "includeAddress": false,
  "includeElevation": false,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `place_name` | Place name |
| `google_place_id` | Google place id |
| `latitude` | Latitude |
| `longitude` | Longitude |
| `elevation_meters` | Elevation meters |
| `description` | Description |
| `address` | Address |
| `data_source` | Data source |
| `url` | Url |
| `columns` | Columns |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-earth-location-coordinate-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
