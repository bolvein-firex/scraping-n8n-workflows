# YouTube Channel Video Catalog & Profile Scraper: free n8n workflow

A free n8n workflow that runs the [YouTube Channel Video Catalog & Profile Scraper](https://apify.com/vexaloom-labs/youtube-channel-video-catalog-and-profile-scraper) Apify Actor and returns `title`, `viewCount`, `duration`, `publishedTimeText`, `url` and more as clean, deduped rows for Google Sheets or your next node.

- Job: YouTube channel video catalog scraper
- Platform: YouTube
- Workflow file: [workflows/youtube-channel-video-catalog-and-profile-scraper.json](../workflows/youtube-channel-video-catalog-and-profile-scraper.json) (import link: `https://scraperfinder.com/n8n/youtube-channel-video-catalog-and-profile-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/youtube-channel-video-catalog-and-profile-scraper/
- Actor: https://apify.com/vexaloom-labs/youtube-channel-video-catalog-and-profile-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/youtube-channel-video-catalog-and-profile-scraper/

## Watch the Short

- [Stop checking creator tabs; use a catalog](https://www.youtube.com/shorts/xDHs0bY3IkI)

## What it does

Get a YouTube channel's profile details (subscribers, description, links, verification) together with its full video, Shorts, playlist, podcast or live-stream catalog — exact views, likes, and publish dates, for one channel or many at once.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `channelUrls` | array | yes |  | YouTube channel URLs, handles (@username), or channel IDs (UCxxx). Accepts any format. |
| `maxVideos` | integer | no | 50 | Maximum number of videos to scrape per channel. Set to 0 to get only channel info without videos. |
| `sortVideosBy` | string | no | newest | How to sort the channel's video listings. If YouTube does not offer the chosen sort for a channel, newest-first is used. |
| `sortShortsBy` | string | no | newest | How to sort the channel's Shorts listing (when includeShorts is enabled). Falls back to newest-first when the channel offers no Shorts sort. |
| `includeAbout` | boolean | no | true | Extract total views, join date, location, country, and external links from the channel About page. |
| `includeShorts` | boolean | no | false | Scrape the channel Shorts tab and include Shorts in the output. |
| `maxShorts` | integer | no | 20 | Maximum number of Shorts to return (when includeShorts is enabled). |
| `includeLiveVideos` | boolean | no | false | Scrape the channel Live/Streams tab and include live, upcoming, and past streams. |
| `maxLiveVideos` | integer | no | 20 | Maximum live/stream videos to return (when includeLiveVideos is enabled). |
| `includePlaylists` | boolean | no | false | Scrape the channel Playlists tab and include playlist metadata in the output. |
| `maxPlaylists` | integer | no | 20 | Maximum number of playlists to scrape (when includePlaylists is enabled). |
| `includePodcasts` | boolean | no | false | Scrape the channel Podcasts tab and include podcast shows (when the channel has one). |

9 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "channelUrls": [
    "https://www.youtube.com/@Apify"
  ],
  "maxVideos": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxVideos` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `title` | Title |
| `videoId` | Video ID |
| `viewCount` | Views |
| `duration` | Duration |
| `publishedTimeText` | Published |
| `url` | URL |
| `authorMetadata.channelName` | Channel |
| `authorMetadata.subscriberCount` | Subscribers |

The full dataset has 41 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/youtube-channel-video-catalog-and-profile-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
