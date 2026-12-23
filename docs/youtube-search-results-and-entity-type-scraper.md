# YouTube Search Results & Entity Type Scraper: free n8n workflow

A free n8n workflow that runs the [YouTube Search Results & Entity Type Scraper](https://apify.com/vexaloom-labs/youtube-search-results-and-entity-type-scraper) Apify Actor and returns `title`, `channelName`, `viewCount`, `publishedAt`, `publishedTimeText` and more as clean, deduped rows for Google Sheets or your next node.

- Job: YouTube search results scraper
- Platform: YouTube
- Workflow file: [workflows/youtube-search-results-and-entity-type-scraper.json](../workflows/youtube-search-results-and-entity-type-scraper.json) (import link: `https://scraperfinder.com/n8n/youtube-search-results-and-entity-type-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/youtube-search-results-and-entity-type-scraper/
- Actor: https://apify.com/vexaloom-labs/youtube-search-results-and-entity-type-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/youtube-search-results-and-entity-type-scraper/

## Watch the Short

- [Track competitor YouTube uploads in one sheet](https://www.youtube.com/shorts/cENEfxTSy1Y)

## What it does

Search YouTube for videos, Shorts, channels, playlists, or movies. Get views, duration, channel data, plus optional exact views and likes, dates, categories, and tags when available. Filter by date, duration, features, market, and language.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `searchQueries` | array | yes |  | One or more YouTube search terms. Each query is scraped separately and its results are combined in the dataset. |
| `maxResults` | integer | no | 20 | Maximum number of results per query. YouTube may serve fewer rows for a given query, entity type, session, or IP; the run reports the requested and actual counts and whether the… |
| `scrapeAllResults` | boolean | no | false | Keep loading pages until YouTube stops offering results. This ignores Max Results Per Query and can take longer on broad searches. |
| `sortBy` | string | no | relevance | Order of the search results. YouTube currently supports relevance and popularity (view count). |
| `uploadDate` | string | no |  | Only return results uploaded in the selected period. Applies to videos and Shorts. |
| `type` | string | no |  | Restrict results to one entity type. Legacy plural value shorts is accepted and mapped to Shorts. |
| `duration` | string | no |  | Filter videos by length. Applies to video and Shorts searches. |
| `features` | array | no | [] | Filter videos by features. Multiple selections are combined. Legacy aliases cc, location, and purchased are accepted for saved tasks; cc maps to subtitles and the other two are… |
| `market` | string | no | US | Country used for YouTube's search context (gl). Results and labels follow this market. |
| `language` | string | no | auto | Language for YouTube labels and search text (hl). Auto follows the selected market. |
| `includeVideoDetails` | boolean | no | false | Fetch each video's public detail payload to add exact publish date, views, likes, category, tags, and full description. Adds one request per video and makes runs slower. |

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "apify"
  ],
  "maxResults": 25,
  "type": "video"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxResults` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.2:

| Field | Label |
|---|---|
| `videoId` | Video ID |
| `title` | Title |
| `channelName` | Channel |
| `viewCount` | Views |
| `publishedAt` | Published At |
| `publishedTimeText` | Published |
| `duration` | Duration |
| `url` | URL |

The full dataset has 34 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/youtube-search-results-and-entity-type-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
