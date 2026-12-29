# Open-Meteo Weather, Air Quality, NWS Alerts & Tides Lookup: free n8n workflow

A free n8n workflow that runs the [Open-Meteo Weather, Air Quality, NWS Alerts & Tides Lookup](https://apify.com/dataspryva/open-meteo-forecast-historical-and-air-quality) Apify Actor and returns `source`, `location`, `city`, `state`, `county` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Open-Meteo weather, air quality, NWS alerts
- Platform: Open-Meteo
- Workflow file: [workflows/open-meteo-weather-air-quality-nws-alerts-and-tides-lookup.json](../workflows/open-meteo-weather-air-quality-nws-alerts-and-tides-lookup.json) (import link: `https://scraperfinder.com/n8n/open-meteo-weather-air-quality-nws-alerts-and-tides-lookup.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/open-meteo-weather-air-quality-nws-alerts-and-tides-lookup/
- Actor: https://apify.com/dataspryva/open-meteo-forecast-historical-and-air-quality
- Agent skill for the same Actor: https://scraperfinder.com/skills/open-meteo-weather-air-quality-nws-alerts-and-tides-lookup/

## Watch the Short

- [Put your site forecast in one sheet](https://www.youtube.com/shorts/op3Q_oOAW3Q)

## What it does

Get forecasts, historical weather, climate normals, marine, flood and tide data from Open-Meteo, NWS, Met.no, NOAA and Aviation Weather, plus Europe weather alerts, NOAA space weather, EPA AQS and IQAir air quality rankings.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | forecast | What to fetch from the selected source: Open-Meteo datasets, NWS forecasts/alerts/observations, EPA annual AQI, IQAir rankings/city pages, Met.no forecast, NOAA tides, Aviation… |
| `source` | string | no | auto | Which public data source to use. Auto picks the source from the selected mode; set it explicitly to switch provider for a compatible mode. |
| `location` | string | no |  | City to look up automatically (e.g. Berlin, New York, Tokyo). Ignored when coordinates are supplied. |
| `locations` | array | no |  | Optional list of city names to fetch in one run (up to 20). Each is geocoded separately. |
| `coordinates` | string | no |  | Optional semicolon-separated list of latitude,longitude pairs (e.g. "52.52,13.41;48.85,2.35"). Overrides the city fields. |
| `latitude` | number | no |  | Latitude in decimal degrees (-90 to 90). Requires longitude. |
| `longitude` | number | no |  | Longitude in decimal degrees (-180 to 180). Requires latitude. |
| `timezone` | string | no | auto | Timezone for returned data. Use 'auto' to detect automatically from coordinates. |
| `customTimezone` | string | no |  | Any IANA timezone name, e.g. Europe/Lisbon or America/Bogota. Leave empty to use the dropdown. |
| `cellSelection` | string | no | land | How the weather grid cell is chosen around the coordinate. |
| `granularity` | string | no | auto | One record per day, per hour, or a single current-conditions record. Auto = daily for forecast/historical/marine, hourly for air quality. |
| `forecastDays` | integer | no | 7 | Days ahead to fetch. forecast: 1–16; air quality: 1–7; marine: 1–16; flood: 1–366. Ignored when start/end dates are set. |

50 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "location": "Berlin",
  "forecastDays": 1,
  "maxItems": 25,
  "mode": "forecast"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 3.0.2:

| Field | Label |
|---|---|
| `source` | Source |
| `location` | Location |
| `city` | City |
| `state` | State |
| `county` | County |
| `date` | Date |
| `time` | Time |
| `dataGranularity` | Data Granularity |
| `temperature` | Temperature |
| `temperatureMax` | Temperature Max |
| `temperatureMin` | Temperature Min |
| `precipitation` | Precipitation |
| `aqi` | Aqi |
| `weatherDescription` | Weather Description |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/open-meteo-weather-air-quality-nws-alerts-and-tides-lookup.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
