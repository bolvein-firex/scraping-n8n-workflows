# Google Play Top Charts, Collections & Events Tracker: free n8n workflow

A free n8n workflow that runs the [Google Play Top Charts, Collections & Events Tracker](https://apify.com/xyrelith-data/google-play-charts) Apify Actor and returns `rank`, `title`, `developer`, `rating`, `price` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google Play top charts, collections
- Platform: Google Play
- Workflow file: [workflows/google-play-top-charts-collections-and-events-tracker.json](../workflows/google-play-top-charts-collections-and-events-tracker.json) (import link: `https://scraperfinder.com/n8n/google-play-top-charts-collections-and-events-tracker.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-play-top-charts-collections-and-events-tracker/
- Actor: https://apify.com/xyrelith-data/google-play-charts
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-play-top-charts-collections-and-events-tracker/

## What it does

Track Google Play top free, grossing and paid charts by country, category and device, plus editorial collections and in-app live events. Returns ranks, app metadata, pricing, ratings, in-app purchase signals and rank movement between runs.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | charts | What to collect: ranked charts, editorial collections, or in-app events. |
| `country` | string | no | us | Google Play storefront country. Affects chart rankings, prices and availability. |
| `language` | string | no | en | Language for app titles, genres and event text. |
| `section` | string | no | games | Apps, games or kid-friendly content. Category options are filtered by this section in the code. |
| `device` | string | no | phone | Store surface. Watch charts use watch-face/watch-app categories; collections use the device-specific App Store home. |
| `chart` | string | no | topFree | Which top chart to read. |
| `category` | string | no | all | Category to read. "All categories" uses the section default: all apps, all games or kids. |
| `maxRank` | integer | no | 100 | Highest chart position to return (1-200). Google publishes up to 200 ranked entries per chart. |
| `includeDetails` | boolean | no | true | Fetch each app page for rating count, installs range, developer ID/contact, version, update date, ads flag and summary. Adds one request per chart row. |
| `trackRankChanges` | boolean | no | true | Compare this run with the actor's previous run for the same country, section, device, category and chart. Adds previousRank, rankChange and rankMovement. |
| `maxClusters` | integer | no | 20 | Maximum editorial collections to return in collections mode (1-80). |
| `maxAppsPerCluster` | integer | no | 20 | Maximum apps to include in each editorial collection (1-60). |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxRank": 1,
  "includeDetails": false,
  "maxClusters": 3,
  "maxAppsPerCluster": 10,
  "appIds": [
    "com.supercell.clashofclans"
  ],
  "maxEventsPerApp": 3,
  "mode": "charts"
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 1.0.6:

| Field | Label |
|---|---|
| `rank` | Rank |
| `title` | Title |
| `developer` | Developer |
| `categoryName` | Category Name |
| `chart` | Chart |
| `country` | Country |
| `rating` | Rating |
| `price` | Price |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-play-top-charts-collections-and-events-tracker.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
