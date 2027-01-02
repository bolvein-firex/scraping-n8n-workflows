# X Broadcast Viewer History & Replay Link Scraper: free n8n workflow

A free n8n workflow that runs the [X Broadcast Viewer History & Replay Link Scraper](https://apify.com/dataspryva/x-broadcast-viewer-history-and-replay-link-scraper) Apify Actor and returns `title`, `state`, `viewersNow`, `viewersTotal`, `viewerHistoryAvailable` and more as clean, deduped rows for Google Sheets or your next node.

- Job: X broadcast viewer history scraper
- Platform: X
- Workflow file: [workflows/x-broadcast-viewer-history-and-replay-link-scraper.json](../workflows/x-broadcast-viewer-history-and-replay-link-scraper.json) (import link: `https://scraperfinder.com/n8n/x-broadcast-viewer-history-and-replay-link-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/x-broadcast-viewer-history-and-replay-link-scraper/
- Actor: https://apify.com/dataspryva/x-broadcast-viewer-history-and-replay-link-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/x-broadcast-viewer-history-and-replay-link-scraper/

## Watch the Short

- [Keep client X broadcasts in one sheet](https://www.youtube.com/shorts/qz4_2L_skN8)

## What it does

Get a public X broadcast's metadata, viewer counts, HLS replay link, public chat replay, broadcaster profile and thumbnail from a link, ID or post — no login.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `broadcastIds` | array | yes |  | Paste broadcast links such as `https://x.com/i/broadcasts/1YGNrbPLejQGw,` bare broadcast IDs, post links that announce a broadcast, or legacy Periscope links (/v/ or //). |
| `includeViewerStats` | boolean | no | true | Include current/total viewers, the viewer-history graph when X exposes it, and derived peak/average viewers. Turn off for a lighter output. |
| `includeViewerTimeline` | boolean | no | false | Push one "viewer timeline point" row per point of the broadcast's viewer-history graph. No rows are emitted when X provides no graph. |
| `maxViewerTimelinePoints` | integer | no | 0 | Maximum timeline rows per broadcast. 0 means all points. When capped, points are evenly sampled across the full broadcast and each row keeps its original index. |
| `includeReplayVideo` | boolean | no | false | Resolve the HLS playback URL and stream status. For a live broadcast the URL is the live stream; for an ended broadcast it is the replay. |
| `includeChatHistory` | boolean | no | false | Collect text messages from the broadcast's public chat replay after it ends. Live chat and private chats are not collected. |
| `maxChatMessages` | integer | no | 1000 | Maximum public chat text messages per broadcast. Older events and join/heart events are not counted. |
| `includeThumbnail` | boolean | no | true | Store the broadcast cover image in the run's key-value store and return its stable URL plus the original X image URL. |
| `includeBroadcasterProfile` | boolean | no | true | Add the broadcaster's public profile (followers, bio, location, account creation date, pinned posts). Falls back to the compact broadcaster record if the profile is unavailable. |

Starter input (edit it in **Configure input**):

```json
{
  "broadcastIds": [
    "https://x.com/i/broadcasts/1YGNrbPLejQGw"
  ],
  "maxChatMessages": 100
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `title` | Title |
| `state` | State |
| `broadcaster.username` | Broadcaster.username |
| `viewersNow` | Viewers Now |
| `viewersTotal` | Viewers Total |
| `viewerHistoryAvailable` | Viewer History Available |
| `playbackKind` | Playback Kind |
| `scheduledStartAt` | Scheduled Start At |
| `url` | Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/x-broadcast-viewer-history-and-replay-link-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
