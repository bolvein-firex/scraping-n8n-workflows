# Google Videos Search Scraper: Videos Tab & Shorts: free n8n workflow

A free n8n workflow that runs the [Google Videos Search Scraper: Videos Tab & Shorts](https://apify.com/crawlyth-forge/google-videos-search) Apify Actor and returns `title`, `platform`, `channelName`, `duration`, `publishedAt` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google videos search scraper
- Platform: Google
- Workflow file: [workflows/google-videos-search-scraper-videos-tab-and-shorts.json](../workflows/google-videos-search-scraper-videos-tab-and-shorts.json) (import link: `https://scraperfinder.com/n8n/google-videos-search-scraper-videos-tab-and-shorts.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-videos-search-scraper-videos-tab-and-shorts/
- Actor: https://apify.com/crawlyth-forge/google-videos-search
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-videos-search-scraper-videos-tab-and-shorts/

## What it does

Search Google's Videos tab and Short videos tab by keyword, country and language. Export ranked video results with platform, channel, duration, upload date, thumbnails, and resolved video links across YouTube, TikTok, Facebook, Instagram and publisher sites.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search by keyword or paste Google video search URLs. |
| `searchQueries` | array | no |  | One or more keywords or phrases. Each query is searched separately (mode=search). |
| `searchTab` | string | no | videos | Videos tab, Short videos tab, or both (mode=search). |
| `startUrls` | array | no | [] | Paste URLs copied from Google's Videos or Short videos tab (mode=byUrl). The query and tab are read from each URL. |
| `gl` | string | no | us | Google country (gl) used for the result market. |
| `hl` | string | no | auto | Google interface language (hl). Auto uses the country's own language. |
| `timeRange` | string | no | any | Limit results to videos published in this window. |
| `videoDuration` | string | no | any | Limit results by video duration. |
| `platform` | string | no | any | Keep videos from one platform or video host. |
| `safeSearch` | string | no | off | Google SafeSearch level for the search. |
| `maxItems` | integer | no | 50 | Hard cap on the total number of records returned. |
| `maxPagesPerQuery` | integer | no | 10 | How many result pages to fetch for each query and tab. Most searches stop earlier when Google runs out. |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "cooking pasta"
  ],
  "hl": "en",
  "maxItems": 25,
  "maxPagesPerQuery": 1,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.10:

| Field | Label |
|---|---|
| `title` | Caption |
| `platform` | Platform |
| `channelName` | Creator |
| `duration` | Duration |
| `publishedAt` | Published |
| `videoUrl` | Video URL |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-videos-search-scraper-videos-tab-and-shorts.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
