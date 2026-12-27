# Google Maps Geocoder with Postal Code & Census FIPS Lookup: free n8n workflow

A free n8n workflow that runs the [Google Maps Geocoder with Postal Code & Census FIPS Lookup](https://apify.com/vexaloom-labs/google-maps-address-and-coordinate-geocoding) Apify Actor and returns `source`, `mode`, `inputAddress`, `inputLocation`, `resolved` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google Maps geocoder
- Platform: Google Maps
- Workflow file: [workflows/google-maps-address-and-coordinate-geocoding-lookup.json](../workflows/google-maps-address-and-coordinate-geocoding-lookup.json) (import link: `https://scraperfinder.com/n8n/google-maps-address-and-coordinate-geocoding-lookup.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-maps-address-and-coordinate-geocoding-lookup/
- Actor: https://apify.com/vexaloom-labs/google-maps-address-and-coordinate-geocoding
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-maps-address-and-coordinate-geocoding-lookup/

## Watch the Short

- [Stop mapping listing addresses one by one](https://www.youtube.com/shorts/-0lOqfJ73XA)

## What it does

Convert addresses, places and Place IDs to coordinates and back with Google Maps, look up postal codes in ~70 countries, map US coordinates to census FIPS codes, plus US Census, Open-Meteo, UK postcode and ArcGIS lookups. No API key.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Which lookup service to use. Auto picks Google Maps for address, reverse and Place ID modes, Zippopotam for postal-code modes, and FCC for censusBlock mode. |
| `mode` | string | no |  | What to look up: forward geocoding (address/place to coordinates), reverse geocoding (coordinates to address/geography), Place ID resolution, mixed Google batch, postal-code… |
| `address` | string | no |  | One address, landmark, business name or place name for forward geocoding. Works with Google Maps, US Census (addresses), Open-Meteo (place names) and ArcGIS. |
| `addresses` | array | no |  | One address or place name per line for forward geocoding. Works with Google Maps, US Census (US addresses), Open-Meteo (place names) and ArcGIS. |
| `postalCodes` | array | no |  | One or more postal or ZIP codes for postalCode mode. Zippopotam supports about 70 countries and spaces/hyphens (e.g. |
| `state` | string | no |  | State or region abbreviation as Zippopotam indexes it (e.g. CA for California, BE for Berlin). Used by mode=placeToPostalCode. |
| `city` | string | no |  | City or place name to resolve into postal codes (e.g. Beverly Hills). Used by mode=placeToPostalCode. |
| `location` | object | no |  | One coordinate pair as {"lat": 40.7484, "lng": -73.9857} (or {"latitude": ..., "longitude": ...}). |
| `locations` | array | no |  | A list of coordinate objects. Each item is {"lat": 40.7484, "lng": -73.9857}, {"latitude": ..., "longitude": ..., "label": "HQ"} or a "lat,lng" string. |
| `latitude` | number | no |  | Latitude in decimal degrees for a single census block or US Census coordinate lookup (e.g. 40.7128). Used together with longitude; location/locations also work. |
| `longitude` | number | no |  | Longitude in decimal degrees for a single census block or US Census coordinate lookup (e.g. -74.0060). Used together with latitude; location/locations also work. |
| `label` | string | no |  | Optional name attached to a single FCC census block result (e.g. HQ, New York City). Included as-is in the output record. |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "forward",
  "addresses": [
    "1600 Amphitheatre Parkway, Mountain View, CA"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.2.1:

| Field | Label |
|---|---|
| `source` | Source |
| `mode` | Mode |
| `inputAddress` | Input Address |
| `inputLocation` | Input Location |
| `inputPlaceId` | Input Place Id |
| `resolved` | Resolved |
| `name` | Name |
| `formattedAddress` | Formatted Address |
| `location` | Location |
| `latitude` | Latitude |
| `longitude` | Longitude |
| `placeId` | Place Id |
| `featureId` | Feature Id |
| `plusCode` | Plus Code |
| `addressComponents` | Address Components |
| `postalCode` | Postal Code |
| `country` | Country |
| `countryCode` | Country Code |
| `placeName` | Place Name |
| `state` | State |
| `stateAbbreviation` | State Abbreviation |
| `blockFips` | Block Fips |
| `tractFips` | Tract Fips |
| `countyFips` | County Fips |
| `countyName` | County Name |
| `stateFips` | State Fips |
| `stateCode` | State Code |
| `stateName` | State Name |
| `categoryName` | Category Name |
| `timezone` | Timezone |
| `resultLevel` | Result Level |
| `distanceMeters` | Distance Meters |
| `googleMapsUrl` | Google Maps Url |

The full dataset has 52 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `placeId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-maps-address-and-coordinate-geocoding-lookup.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
