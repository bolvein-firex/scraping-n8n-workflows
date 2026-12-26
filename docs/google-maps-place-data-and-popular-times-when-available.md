# Google Maps Place Data & Popular Times (When Available): free n8n workflow

A free n8n workflow that runs the [Google Maps Place Data & Popular Times (When Available)](https://apify.com/nimbryxo-studio/google-maps-popular-times-and-live-busyness) Apify Actor and returns `businessName`, `cid`, `phone`, `rating`, `reviewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google Maps place data
- Platform: Google Maps
- Workflow file: [workflows/google-maps-place-data-and-popular-times-when-available.json](../workflows/google-maps-place-data-and-popular-times-when-available.json) (import link: `https://scraperfinder.com/n8n/google-maps-place-data-and-popular-times-when-available.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-maps-place-data-and-popular-times-when-available/
- Actor: https://apify.com/nimbryxo-studio/google-maps-popular-times-and-live-busyness
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-maps-place-data-and-popular-times-when-available/

## What it does

Scrape Google Maps places by URL, Place ID or query: address, phone, rating, hours, Plus Code, photos and review summary. Popular Times and live busyness appear only when Google serves them; limited view places return honest basic records.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `placeUrls` | array | no |  | Google Maps place URLs — copy the full URL from the address bar while viewing a place (short maps.app.goo.gl links also work). |
| `placeIds` | array | no |  | Google Place IDs beginning with ChIJ (for example ChIJaXQRs6lZwokRY6EFpJnhNNE). Recommended for monitoring fixed lists: each ID always points to the same place. |
| `searchQueries` | array | no |  | Google Maps search terms, for example "McDonald's Times Square New York" or "coffee shop Vancouver". |
| `language` | string | no | en | Language of the Google Maps pages; text fields such as the live label and open status are returned in this language. |
| `maxConcurrency` | integer | no | 3 | How many places are scraped at the same time. Higher values finish large lists faster and need more run memory (about 1 GB per parallel place; the actor lowers this automatically… |
| `maxAttemptsPerPlace` | integer | no | 8 | Maximum number of fresh attempts for one place before it is reported as unavailable. Lower values cap time and cost for hard-to-reach places; higher values maximise coverage. |
| `placeTimeoutSecs` | integer | no | 240 | Hard time limit for one place across all of its attempts. |
| `includeFailedPlaces` | boolean | no | false | Also output one record per place (or search query) for which no place data could be resolved, with the reason and number of attempts. |
| `includeOpeningHours` | boolean | no | true | Return the week's opening hours as structured day-by-day entries. The actor opens Google's "See more hours" panel when needed and reads only the hours Google publishes; closed… |
| `includePhotos` | boolean | no | false | Return absolute URLs of the place photos Google shows, including its gallery when available. Photos are omitted by default to keep records compact. |
| `maxPhotos` | integer | no | 10 | How many photo URLs to return per place when photos are included. |
| `includeLatestReviews` | boolean | no | false | Also return each place's newest Google reviews (exact date, rating, text) and flag reviews that mention the place closing, such as "final weekend", "it was closed" or "permanently… |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "placeUrls": [
    "https://www.google.com/maps/place/McDonald%27s/@40.7577297,-73.9853627,17z/data=!3m1!4b1!4m6!3m5!1s0x89c2597777397641:0x4387a82ee10d3e3b!8m2!3d40.7577297!4d-73.9853627!16s%2Fg%2F11fld77pvs"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `businessName` | Business name |
| `placeId` | Place ID |
| `featureId` | Feature ID |
| `cid` | CID |
| `category` | Category |
| `address` | Address |
| `latitude` | Latitude |
| `longitude` | Longitude |
| `timezone` | Time zone |
| `phone` | Phone |
| `website` | Website |
| `plusCode` | Plus Code |
| `profileImageUrl` | Photo |
| `photos` | Photos |
| `rating` | Rating |
| `reviewCount` | Reviews |
| `reviewSummary` | Review summary |
| `businessStatus` | Listing status |
| `isOpenNow` | Open now |
| `openStatusText` | Open status |
| `openingHours` | Opening hours |
| `popularTimesHasData` | Has popular times |
| `popularTimesAvailable` | Popular times available |
| `dataStatus` | Data status |
| `limitedViewReason` | Limited-view reason |
| `liveReadingStatus` | Live reading status |
| `currentBusyness` | Live busyness (%) |
| `usualBusyness` | Usual busyness (%) |
| `liveToUsualRatio` | Live / usual |
| `currentBusynessLevel` | Live label |
| `currentBusynessDay` | Live reading day |
| `currentBusynessHour` | Live reading hour |
| `currentBusynessText` | Live text |
| `typicalTimeSpent` | Typical time spent |
| `popularTimes` | Popular times (hourly) |
| `closureMentionCount` | Closure mentions |
| `latestReviewAt` | Latest review |
| `googleMapsUrl` | Google Maps link |
| `attempts` | Attempts |

The full dataset has 12 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `placeId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-maps-place-data-and-popular-times-when-available.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
