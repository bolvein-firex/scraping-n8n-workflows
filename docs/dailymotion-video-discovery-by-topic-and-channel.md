# Video Discovery: Dailymotion, TED, Vimeo, YouTube & More: free n8n workflow

A free n8n workflow that runs the [Video Discovery: Dailymotion, TED, Vimeo, YouTube & More](https://apify.com/dataspryva/dailymotion-video-discovery-by-topic-and-channel) Apify Actor and returns `source`, `title`, `ownerUsername`, `views`, `likes` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Video discovery
- Platform: YouTube
- Workflow file: [workflows/dailymotion-video-discovery-by-topic-and-channel.json](../workflows/dailymotion-video-discovery-by-topic-and-channel.json) (import link: `https://scraperfinder.com/n8n/dailymotion-video-discovery-by-topic-and-channel.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/dailymotion-video-discovery-by-topic-and-channel/
- Actor: https://apify.com/dataspryva/dailymotion-video-discovery-by-topic-and-channel
- Agent skill for the same Actor: https://scraperfinder.com/skills/dailymotion-video-discovery-by-topic-and-channel/

## What it does

Search Dailymotion, TED Talks, Vimeo, YouTube, Internet Archive and PeerTube by keyword, topic, channel, speaker or playlist. Get views, likes, durations, dates, tags, speakers, languages, channel details and thumbnails.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. Dailymotion modes: search, trending, byTopic, byUser, byPlaylist, byVideoIds, searchUsers. TED modes: byUrls, byTopic, bySearch, bySpeaker, byPlaylist, browse. |
| `source` | string | no | auto | Which site to read. `auto` detects TED modes/fields, URL hosts and the selected topic; Dailymotion is the default for target modes. |
| `searchQueries` | array | no |  | One or more keywords to search (mode=search, bySearch, searchUsers). Each query is paginated up to Max items. Existing tasks with the old `searchQuery` field keep working. |
| `topic` | string | no | news | Dailymotion category (17 built-ins), TED topic slug (source=tedtalks), or a subject keyword when source=internetarchive and mode=byTopic. |
| `videoIds` | array | no | [] | Specific videos to look up (mode=byVideoIds, or TED byUrls). Accepts Dailymotion IDs/URLs, TED talk URLs/slugs, archive.org identifiers/URLs, Vimeo video IDs/URLs, or PeerTube… |
| `sortBy` | string | no | relevance | Result order. Dailymotion values apply where its API supports them; other sources map the closest reliable order (recent/old, visited/popular/trending) and warn when a value is… |
| `language` | string | no |  | Only include videos in this language. Leave as All languages for every language. Dailymotion maps zh-cn/zh-tw to zh; other sources apply the closest language match. |
| `country` | string | no |  | Only include Dailymotion videos published from this country (mode=search, trending). Leave as All countries for every country; other sources ignore this filter with a warning. |
| `verifiedOnly` | boolean | no | false | Only include Dailymotion videos from verified channels (mode=search, trending). Other sources ignore this filter with a warning. |
| `liveOnly` | boolean | no | false | Only include Dailymotion live streams instead of on-demand videos. Other sources ignore this filter with a warning. |
| `tag` | string | no |  | Only include records carrying this tag/subject (Dailymotion tags, Internet Archive subject, PeerTube tags, Vimeo tags, TED topics/speakers). Example: `jazz`. |
| `createdAfter` | string | no |  | Only include videos published on or after this date, as `YYYY-MM-DD`. Applied server-side on Dailymotion and client-side on TED and the other sources. |

9 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "technology news"
  ],
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Title |
| `ownerUsername` | Owner Username |
| `views` | Views |
| `likes` | Likes |
| `duration` | Duration |
| `publishedAt` | Published At |
| `videoUrl` | Video Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/dailymotion-video-discovery-by-topic-and-channel.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
