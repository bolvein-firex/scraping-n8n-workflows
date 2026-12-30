# Waze Live Traffic: Alerts, Jams & Routes: free n8n workflow

A free n8n workflow that runs the [Waze Live Traffic: Alerts, Jams & Routes](https://apify.com/xyrelith-data/waze-live-traffic-alerts-jams-routes) Apify Actor and returns `alertCategory`, `street`, `city`, `country`, `level` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Waze live traffic
- Platform: Waze
- Workflow file: [workflows/waze-live-traffic-alerts-jams-and-routes.json](../workflows/waze-live-traffic-alerts-jams-and-routes.json) (import link: `https://scraperfinder.com/n8n/waze-live-traffic-alerts-jams-and-routes.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/waze-live-traffic-alerts-jams-and-routes/
- Actor: https://apify.com/xyrelith-data/waze-live-traffic-alerts-jams-routes
- Agent skill for the same Actor: https://scraperfinder.com/skills/waze-live-traffic-alerts-jams-and-routes/

## Watch the Short

- [See road closures before dispatch](https://www.youtube.com/shorts/yZfbt6_Wk3E)

## What it does

Live Waze map intelligence: road-closure alerts and traffic jams for any bounding box, city radius or route, plus route alternatives and optional polling for time series.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | bbox | bbox reads north/south/west/east; radius geocodes a place or uses centerLat/centerLng; route builds driving alternatives between two points. |
| `north` | number | no | 40.775 | Northern edge of the bounding box (bbox mode). |
| `south` | number | no | 40.74 | Southern edge of the bounding box. |
| `west` | number | no | -74.01 | Western edge of the bounding box. |
| `east` | number | no | -73.96 | Eastern edge of the bounding box. |
| `location` | string | no |  | Place to geocode for radius mode, e.g. 'Times Square, New York'. A 'lat,lng' string is also accepted. When set, it wins over centerLat/centerLng. |
| `centerLat` | number | no | 40.758 | Latitude of the radius center. Used when location is empty. |
| `centerLng` | number | no | -73.9855 | Longitude of the radius center. Used when location is empty. |
| `radiusKm` | number | no | 2 | Radius around the center. Larger areas are tiled automatically when Waze caps a result list. |
| `fromLocation` | string | no |  | Origin place or address for route mode. When set, it wins over fromLat/fromLng. |
| `fromLat` | number | no | 40.758 | Latitude of the route origin. |
| `fromLng` | number | no | -73.9855 | Longitude of the route origin. |

20 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "centerLat": 0,
  "centerLng": 0,
  "radiusKm": 1,
  "fromLat": 0,
  "fromLng": 0,
  "toLat": 0,
  "toLng": 0,
  "routeAlternatives": 1,
  "maxItems": 25,
  "includeLineGeometry": false,
  "autoTile": false,
  "tileDepth": 0,
  "enrichArea": false,
  "maxPolls": 1,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.4:

| Field | Label |
|---|---|
| `alertCategory` | Alert Category |
| `alertType` | Alert Type |
| `street` | Street |
| `city` | City |
| `country` | Country |
| `level` | Level |
| `severity` | Severity |
| `distanceMeters` | Distance Meters |
| `reportedAt` | Reported At |
| `polledAt` | Polled At |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/waze-live-traffic-alerts-jams-and-routes.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
