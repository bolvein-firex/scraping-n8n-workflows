# TikTok Stories & LIVE Stream Archiver: free n8n workflow

A free n8n workflow that runs the [TikTok Stories & LIVE Stream Archiver](https://apify.com/crawlyth-forge/tiktok-stories-live-archiver) Apify Actor and returns `recordStatus`, `username`, `roomTitle`, `createdAt`, `peakViewers` and more as clean, deduped rows for Google Sheets or your next node.

- Job: TikTok stories
- Platform: TikTok
- Workflow file: [workflows/tiktok-stories-and-live-stream-archiver.json](../workflows/tiktok-stories-and-live-stream-archiver.json) (import link: `https://scraperfinder.com/n8n/tiktok-stories-and-live-stream-archiver.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/tiktok-stories-and-live-stream-archiver/
- Actor: https://apify.com/crawlyth-forge/tiktok-stories-live-archiver
- Agent skill for the same Actor: https://scraperfinder.com/skills/tiktok-stories-and-live-stream-archiver/

## What it does

Archive the active TikTok stories and LIVE broadcasts of a watchlist of creators, cookielessly. Saves story videos and photos plus bounded LIVE recordings to the key-value store with full metadata.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `usernames` | array | yes |  | Usernames, @handles, profile URLs, story URLs or LIVE URLs. Duplicates are removed. The prefill checks Jason Derulo, who posts stories regularly. |
| `mode` | string | no | both | Stories saves each active story; LIVE checks for a live broadcast and records it; Both does the two passes over the same watchlist. |
| `maxStoriesPerProfile` | integer | no | 10 | Newest stories kept per creator. 0 keeps every active story. A value of 1 is the lightest daily run. |
| `storyOrder` | string | no | newest | Order rows within each creator. Newest first is convenient for monitoring; oldest first replays a story in posting order. |
| `downloadMedia` | boolean | no | true | Save each story video or photo slide to the key-value store and add durable links to the row. Turn off to keep only TikTok's temporary source URLs. |
| `includeProfileStatus` | boolean | no | true | Write one status row when a creator has no active story, is offline, private or missing. Keeps scheduled runs and the daily test informative. |
| `maxLiveRooms` | integer | no | 1 | How many live creators on the watchlist are recorded per run. Other live creators are listed with a skipped status. |
| `maxRecordSeconds` | integer | no | 60 | Hard stop for one broadcast. Recording stops earlier if the stream ends. The cap keeps compute and storage predictable. |
| `clipMinutes` | integer | no | 0 | 0 keeps one file. A positive value also saves consecutive N-minute clips of the recording. |
| `audioOnly` | boolean | no | false | Extract a compact M4A audio file instead of keeping the recorded video. |

Starter input (edit it in **Configure input**):

```json
{
  "usernames": [
    "jasonderulo"
  ],
  "maxStoriesPerProfile": 1,
  "maxRecordSeconds": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxRecordSeconds` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `contentType` | Content Type |
| `recordStatus` | Record Status |
| `username` | Username |
| `storyType` | Story Type |
| `storyId` | Story Id |
| `roomTitle` | Room Title |
| `createdAt` | Created At |
| `expiresAt` | Expires At |
| `archivedAt` | Archived At |
| `peakViewers` | Peak Viewers |

The full dataset has 7 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/tiktok-stories-and-live-stream-archiver.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
