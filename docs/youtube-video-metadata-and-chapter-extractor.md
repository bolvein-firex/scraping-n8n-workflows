# YouTube Video Metadata & Chapter Extractor: free n8n workflow

A free n8n workflow that runs the [YouTube Video Metadata & Chapter Extractor](https://apify.com/vexaloom-labs/youtube-video-metadata-and-chapter-extractor) Apify Actor and returns `url`, `title`, `viewCount`, `likeCount`, `commentCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: YouTube video metadata scraper
- Platform: YouTube
- Workflow file: [workflows/youtube-video-metadata-and-chapter-extractor.json](../workflows/youtube-video-metadata-and-chapter-extractor.json) (import link: `https://scraperfinder.com/n8n/youtube-video-metadata-and-chapter-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/youtube-video-metadata-and-chapter-extractor/
- Actor: https://apify.com/vexaloom-labs/youtube-video-metadata-and-chapter-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/youtube-video-metadata-and-chapter-extractor/

## Watch the Short

- [Put YouTube research in one sheet](https://www.youtube.com/shorts/7aje3REbe24)

## What it does

Get metadata for any public YouTube video or Short: exact view and like counts, publish times, manual and automatic chapters, heatmap, caption tracks, live status and comments, from a URL or video ID.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `videoUrls` | array | yes |  | YouTube watch, youtu.be, Shorts, embed or live links, or 11-character video IDs. Duplicates are removed. |
| `maxComments` | integer | no | 0 | Maximum comment texts to collect per video. Set to 0 to skip comments. The display comment count is extracted separately. |
| `includeChapters` | boolean | no | true | Extract manual and automatic chapters with title, start, end and source. |
| `includeHeatmap` | boolean | no | false | Add the Most replayed heatmap segments and labels when YouTube provides them. |
| `includeEndscreen` | boolean | no | true | Extract endscreen elements shown at the end of the video. |
| `includeCards` | boolean | no | false | Extract interactive info cards embedded in the video. |
| `includeTranscriptMetadata` | boolean | no | true | List available caption tracks with language and manual or auto-generated status. |
| `includeTranscript` | boolean | no | true | Download the transcript when a caption track is available. Adds one request per video. |
| `includeRelatedVideos` | integer | no | 0 | Number of related videos to extract from the watch page sidebar. 0 skips them. |

Starter input (edit it in **Configure input**):

```json
{
  "videoUrls": [
    "jNQXAC9IVRw",
    "dQw4w9WgXcQ",
    "M7lc1UVf-VE"
  ],
  "includeEndscreen": false,
  "includeTranscript": false
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxComments` = 0, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `videoId` | Video ID |
| `url` | URL |
| `title` | Title |
| `channelName` | Channel |
| `viewCount` | Views |
| `likeCount` | Likes |
| `commentCount` | Comments |
| `durationSeconds` | Duration (s) |
| `publishedDate` | Published |
| `publishedAt` | Published at |
| `category` | Category |
| `playabilityStatus` | Playability Status |
| `isPlayable` | Is Playable |
| `isAgeGated` | Age Gated |
| `commentsDisabled` | Comments Disabled |
| `success` | Success |

The full dataset has 44 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/youtube-video-metadata-and-chapter-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
