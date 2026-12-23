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
| `mode` | string | no |  | Forward turns an address, place name or postal code into coordinates. Reverse turns a coordinate pair into the nearest address. Place ID resolves a Google Place ID or Maps URL. |
| `address` | string | no |  | One address, landmark, business name or postal code for forward geocoding. Example: 1600 Amphitheatre Parkway, Mountain View, CA. |
| `addresses` | array | no |  | One address, place name or postal code per line. Add a country bias for ambiguous postal codes. A lat,lng line is treated as reverse geocoding. |
| `location` | object | no |  | One reverse-geocoding point as {"lat": 40.7484, "lng": -73.9857}. Decimal degrees, WGS84. |
| `locations` | array | no |  | A list of reverse-geocoding points. Each item is {"lat": 40.7484, "lng": -73.9857} or a "lat,lng" string. |
| `placeId` | string | no |  | One Google Place ID (starts with ChIJ) or a full Google Maps place URL. Returns the place's address, coordinates and structured components. |
| `placeIds` | array | no |  | One Google Place ID or Google Maps place URL per line. |
| `language` | string | no | en | Language of the returned names, formatted address and country names. Google Maps translates the result; it does not translate the input. |
| `country` | string | no |  | Optional ISO 3166-1 alpha-2 country code. The country name is appended to forward queries so an ambiguous address is resolved in that country first. Leave empty for no bias. |

Starter input (edit it in **Configure input**):

```json
{
  "mode": "forward",
  "addresses": [
    "1600 Amphitheatre Parkway, Mountain View, CA"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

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
