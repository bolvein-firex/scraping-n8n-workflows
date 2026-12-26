# Amazon Live Shoppable Stream & Creator Tracker: free n8n workflow

A free n8n workflow that runs the [Amazon Live Shoppable Stream & Creator Tracker](https://apify.com/crawlyth-forge/amazon-live-scraper) Apify Actor and returns `status`, `title`, `creatorName`, `startTime`, `productCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Amazon live shoppable stream
- Platform: Amazon
- Workflow file: [workflows/amazon-live-shoppable-stream-and-creator-tracker.json](../workflows/amazon-live-shoppable-stream-and-creator-tracker.json) (import link: `https://scraperfinder.com/n8n/amazon-live-shoppable-stream-and-creator-tracker.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/amazon-live-shoppable-stream-and-creator-tracker/
- Actor: https://apify.com/crawlyth-forge/amazon-live-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/amazon-live-shoppable-stream-and-creator-tracker/

## Watch the Short

- [Find the creators showing electronics live](https://www.youtube.com/shorts/xjXmJb2knZE)

## What it does

Track Amazon Live shoppable livestreams and their creators across supported marketplaces. Collect live, upcoming and replay streams with timing, thumbnails, creator profiles, categories and every featured product: ASIN, title, price, list price, deal badge, rating and review count.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | streams | What to collect: browse a stream feed, discover creators, list a creator's recent streams, or resolve exact streams. |
| `feed` | string | no | forYou | (mode=streams) Which Amazon Live feed to browse. The Top Livestreams and Category feeds are populated on Amazon.com; For You and Upcoming are available on every supported… |
| `category` | string | no | electronics | (mode=streams, feed=category) Amazon Live category channel to browse. Category channels are populated on Amazon.com; other marketplaces return their For You feed only. |
| `status` | string | no | all | Keep only live streams, upcoming streams, replays, or all of them. |
| `marketplace` | string | no | amazon.com | Amazon marketplace whose Amazon Live catalog to collect. Full stream and product detail: Amazon.com and Amazon.in. Feed-level coverage only: Amazon.co.uk, Amazon.de and Amazon.fr. |
| `streamedWithinDays` | integer | no |  | Optional. Keep streams that started within this many days. Upcoming streams are not excluded. |
| `creatorType` | string | no | all | Keep only brand channels, influencer channels, or both. |
| `minDurationMinutes` | integer | no |  | Optional. Drop finished streams shorter than this. Streams whose duration is not published pass through. |
| `keyword` | string | no |  | Optional. Keep streams whose title contains this text (case-insensitive). |
| `creators` | array | no | [] | (mode=creators, creatorStreams) Creator names, Amazon Live channel URLs or channel IDs. Leave empty in mode=creators to use Amazon's featured creators. |
| `streamUrls` | array | no | [] | (mode=streamDetails) Amazon Live broadcast URLs or broadcast IDs. |
| `includeProducts` | boolean | no | true | Fetch title, price, list price, deal badge, rating and review count for each product shown during the stream. |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxProductsPerStream": 3,
  "maxItems": 25,
  "mode": "streams",
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `status` | Status |
| `title` | Title |
| `creatorName` | Creator Name |
| `startTime` | Start Time |
| `productCount` | Product Count |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/amazon-live-shoppable-stream-and-creator-tracker.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
