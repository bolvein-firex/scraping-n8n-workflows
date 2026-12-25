# Twitch Live Stream, Channel & VOD Metadata Extractor: free n8n workflow

A free n8n workflow that runs the [Twitch Live Stream, Channel & VOD Metadata Extractor](https://apify.com/vexaloom-labs/twitch-live-stream-channel-and-vod-metadata) Apify Actor and returns `title`, `channelName`, `displayName`, `viewersCount`, `viewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Twitch live stream, channel scraper
- Platform: Twitch
- Workflow file: [workflows/twitch-live-stream-channel-and-vod-metadata-extractor.json](../workflows/twitch-live-stream-channel-and-vod-metadata-extractor.json) (import link: `https://scraperfinder.com/n8n/twitch-live-stream-channel-and-vod-metadata-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/twitch-live-stream-channel-and-vod-metadata-extractor/
- Actor: https://apify.com/vexaloom-labs/twitch-live-stream-channel-and-vod-metadata
- Agent skill for the same Actor: https://scraperfinder.com/skills/twitch-live-stream-channel-and-vod-metadata-extractor/

## Watch the Short

- [Twitch research without the weekly tab crawl](https://www.youtube.com/shorts/Z310zru69Lk)

## What it does

Get Twitch top live streams, channel profiles with socials and schedules, category directories and VODs, VOD and clip metadata, search results, or resolved twitch.tv URLs.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | topStreams | What to fetch. |
| `searchQuery` | string | no | lirik | Free-text query for `mode=search` — matches channels, categories, and videos. |
| `searchType` | string | no | all | Restrict search results to one index. `all` returns channels, categories, and videos. |
| `channelName` | string | no |  | Twitch channel login or channel URL, e.g. `lirik` or `https://www.twitch.tv/lirik`. |
| `channelNames` | array | no | [] | Batch channel logins or channel URLs. Duplicates and the single `channelName` are merged. |
| `categorySlug` | string | no |  | Category slug (`just-chatting`), exact name (`Just Chatting`), or directory URL. |
| `videoId` | string | no |  | Twitch VOD ID or VOD URL, e.g. `2766365638`. |
| `videoIds` | array | no | [] | Batch VOD IDs or VOD URLs. Duplicates and the single `videoId` are merged. |
| `clipSlug` | string | no |  | Twitch clip slug or clip URL, e.g. `AcceptablePleasantAuberginePanicVis-EVdxDQ1vsQAQZpBS`. |
| `clipSlugs` | array | no | [] | Batch clip slugs or clip URLs. Duplicates and the single `clipSlug` are merged. |
| `twitchUrls` | array | no | [] | Channel, VOD, clip, or category URLs. Category and channel `/videos` and `/clips` tabs are supported. |
| `language` | string | no | EN | Filter live streams, VODs, and clips to one broadcast language. Leave on `(any)` for no filter. |

15 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "topStreams"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `title` | Title |
| `channelName` | Channel Name |
| `displayName` | Display Name |
| `viewersCount` | Viewers Count |
| `viewCount` | View Count |
| `gameName` | Game Name |
| `url` | Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/twitch-live-stream-channel-and-vod-metadata-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
