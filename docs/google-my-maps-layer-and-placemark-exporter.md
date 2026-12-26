# Google My Maps Layer & Placemark Exporter: free n8n workflow

A free n8n workflow that runs the [Google My Maps Layer & Placemark Exporter](https://apify.com/crawlyth-forge/google-my-maps-exporter) Apify Actor and returns `status`, `mapTitle`, `name`, `layer`, `coordinateCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google my Maps layer
- Platform: Google Maps
- Workflow file: [workflows/google-my-maps-layer-and-placemark-exporter.json](../workflows/google-my-maps-layer-and-placemark-exporter.json) (import link: `https://scraperfinder.com/n8n/google-my-maps-layer-and-placemark-exporter.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-my-maps-layer-and-placemark-exporter/
- Actor: https://apify.com/crawlyth-forge/google-my-maps-exporter
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-my-maps-layer-and-placemark-exporter/

## What it does

Export any public Google My Maps map without a login: layer list, placemark names and descriptions, points, routes, polygons, full coordinates, centroids, icons and colours, custom fields, embedded media and Google Maps links. Optional GeoJSON and KML files.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mapUrls` | array | yes | ["1DpJu2DbYssvxH0XsK6f6iXV6BN4"] | Viewer, edit or embed URLs from a map shared with "Anyone with the link", or the bare mid value. Share URLs with mid=, Drive open?id= links and old msid values are accepted. |
| `maxItems` | integer | no | 10000 | Hard cap on rows written to the dataset, including one map summary row per map. The run stops fetching new maps when it is reached. |
| `includeMapRecords` | boolean | no | true | Write one summary row per map (title, description, layer list, placemark and geometry counts) before its placemark rows. Turn off for placemark-only datasets. |
| `includeGeoJson` | boolean | no | false | Write one GeoJSON file per map plus my-maps-all.geojson (all filtered features) to the run's key-value store. |
| `includeKml` | boolean | no | false | Write the KML that Google served for each map to the run's key-value store as map-.kml. KMZ archives are unpacked to their KML document. |
| `layers` | array | no | [] | Keep only features whose layer name or full layer path contains any of these values (case-insensitive). Leave empty for every layer. |
| `geometryTypes` | array | no | [] | Keep only these feature types. A MultiGeometry row matches when any of its parts matches. Leave empty for every type. |
| `keyword` | string | no |  | Keep features whose name, description, layer, address, phone or custom-field value contains this text (case-insensitive). |
| `proxyConfiguration` | object | no |  | Optional. The actor reads the public KML endpoint directly and falls back to Apify's datacenter proxy by itself. Set this only to force a specific proxy group or country. |

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mapUrls": [
    "1DpJu2DbYssvxH0XsK6f6iXV6BN4"
  ],
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `status` | Status |
| `mapTitle` | Map Title |
| `name` | Name |
| `layer` | Layer |
| `geometryType` | Geometry Type |
| `coordinateCount` | Coordinate Count |
| `googleMapsUrl` | Google Maps Url |

The full dataset has 13 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-my-maps-layer-and-placemark-exporter.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
