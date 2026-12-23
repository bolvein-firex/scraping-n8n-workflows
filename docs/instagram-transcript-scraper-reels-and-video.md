# Instagram Transcript Scraper - Reels & Video: free n8n workflow

A free n8n workflow that runs the [Instagram Transcript Scraper - Reels & Video](https://apify.com/dataspryva/instagram-transcript-scraper-reels-and-video) Apify Actor and returns `status`, `postUrl`, `shortCode`, `likeCount`, `commentCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Instagram transcript scraper
- Platform: Instagram
- Workflow file: [workflows/instagram-transcript-scraper-reels-and-video.json](../workflows/instagram-transcript-scraper-reels-and-video.json) (import link: `https://scraperfinder.com/n8n/instagram-transcript-scraper-reels-and-video.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/instagram-transcript-scraper-reels-and-video/
- Actor: https://apify.com/dataspryva/instagram-transcript-scraper-reels-and-video
- Agent skill for the same Actor: https://scraperfinder.com/skills/instagram-transcript-scraper-reels-and-video/

## Watch the Short

- [Read creator Reels without replaying each one](https://www.youtube.com/shorts/sQqDEfzBX8A)

## What it does

Instagram video to text: paste many reel, post or IGTV links and get each transcript with creator, caption and likes. Reads Instagram captions or uses AI speech-to-text in 29 languages, with optional timestamps per phrase. Export to JSON, CSV or Excel for subtitles and research.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `videoUrls` | array | no |  | List of Instagram video or reel URLs to transcribe. Supports /p/, /reel/, and /tv/ formats. Provide this, usernames, or both. |
| `usernames` | array | no |  | Usernames whose newest posts should be checked for videos. Each entry can be a username (with or without @) or a profile link such as `https://www.instagram.com/natgeo/.` |
| `maxPosts_per_username` | integer | no | 10 | How many of each username's newest posts to check (after the date and pinned-post filters below). |
| `newerThan` | string | no |  | Skip posts published before this date. Leave empty for no date filter. Must be a date from 2000-01-01 up to the day before the run. Applies to usernames only. |
| `skipPinnedPosts` | boolean | no | false | Leave out the posts a profile has pinned to the top of its grid. Applies to usernames only. A pinned post that is also the newest post cannot be recognised and stays in. |
| `transcriptionMethod` | string | no | auto | How to extract transcripts. 'auto' tries native Instagram captions first, then falls back to Whisper AI. 'native' only uses Instagram captions. |
| `whisperModel` | string | no | base | Whisper AI model size. Larger models are more accurate but use more memory and time. Only used when transcription method involves Whisper. |
| `includeSegments` | boolean | no | false | When enabled, the output will include a 'segments' array with per-segment timestamps and text alongside the full transcript. |
| `language` | string | no |  | Language of the video audio. Leave empty for automatic detection. Only used when Whisper is active. |
| `cookies` | string | no |  | Optional. Leave empty to transcribe public videos without signing in. Paste your own Instagram cookies in JSON format to also transcribe age-restricted videos and videos of… |

Starter input (edit it in **Configure input**):

```json
{
  "videoUrls": [
    "https://www.instagram.com/p/Dew5IIlNfMW/"
  ],
  "maxPosts_per_username": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPosts_per_username` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 0.0.6:

| Field | Label |
|---|---|
| `status` | Status |
| `postUrl` | Post Url |
| `shortCode` | Short Code |
| `videoIndex` | Video Index |
| `userName` | User Name |
| `userFullName` | User Full Name |
| `pubDate` | Pub Date |
| `likeCount` | Like Count |
| `commentCount` | Comment Count |
| `fullText` | Full Text |
| `transcriptionMethod` | Transcription Method |
| `segments` | Segments |
| `createdAt` | Created At |
| `columns` | Columns |

The full dataset has 9 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `postUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/instagram-transcript-scraper-reels-and-video.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
