# Google Maps Timezone & Local Time Lookup: free n8n workflow

A free n8n workflow that runs the [Google Maps Timezone & Local Time Lookup](https://apify.com/dataspryva/google-maps-timezone-and-local-time-lookup) Apify Actor and returns `mode`, `inputAddress`, `inputLocation`, `placeName`, `formattedAddress` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google Maps timezone
- Platform: Google Maps
- Workflow file: [workflows/google-maps-timezone-and-local-time-lookup.json](../workflows/google-maps-timezone-and-local-time-lookup.json) (import link: `https://scraperfinder.com/n8n/google-maps-timezone-and-local-time-lookup.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-maps-timezone-and-local-time-lookup/
- Actor: https://apify.com/dataspryva/google-maps-timezone-and-local-time-lookup
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-maps-timezone-and-local-time-lookup/

## What it does

Resolve the IANA timezone, current local time, UTC offset and daylight-saving status for Google Maps places, addresses, Place IDs or coordinates. Single or batch, with no API key, browser or login.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no |  | Coordinates resolves latitude/longitude pairs. Place looks up an address, landmark or business name. Place ID resolves a Google Place ID or Maps URL. |
| `location` | object | no |  | One coordinate as {"lat": 40.7128, "lng": -74.006}. Decimal degrees, WGS84. |
| `locations` | array | no |  | A list of coordinates, each {"lat": 40.7128, "lng": -74.006}. |
| `address` | string | no |  | One address, landmark, business name or postcode. Example: Eiffel Tower, Paris. |
| `addresses` | array | no |  | One address, landmark, business name or postcode per line. |
| `placeId` | string | no |  | One Google Place ID (starts with ChIJ) or a full Google Maps place URL. |
| `placeIds` | array | no |  | One Google Place ID or Google Maps place URL per line. |
| `language` | string | no | en | Language Google Maps uses for returned place names, addresses and country names. It does not translate the query itself. |
| `country` | string | no |  | Optional ISO 3166-1 alpha-2 country code. The country name is added to place and address queries so an ambiguous search resolves in that country first. Leave empty for no bias. |

Starter input (edit it in **Configure input**):

```json
{
  "mode": "coordinates",
  "location": {
    "lat": 40.7128,
    "lng": -74.006
  }
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `mode` | Mode |
| `inputAddress` | Input Address |
| `inputLocation` | Input Location |
| `placeName` | Place Name |
| `formattedAddress` | Formatted Address |
| `timezone` | Timezone |
| `timezoneAbbreviation` | Timezone Abbreviation |
| `utcOffset` | Utc Offset |
| `currentLocalTime` | Current Local Time |
| `currentUtcTime` | Current Utc Time |
| `dayOfWeek` | Day Of Week |
| `isDaylightSavingTime` | Is Daylight Saving Time |
| `googleMapsUrl` | Google Maps Url |

The full dataset has 15 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `placeId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-maps-timezone-and-local-time-lookup.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
