# YouTube Trending Feed Extractor by Category & Market: free n8n workflow

A free n8n workflow that runs the [YouTube Trending Feed Extractor by Category & Market](https://apify.com/nimbryxo-studio/youtube-trending-feed-extractor-by-category) Apify Actor and returns `sourceName`, `title`, `channelName`, `chartViewCount`, `viewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: YouTube trending feed scraper
- Platform: YouTube
- Workflow file: [workflows/youtube-trending-feed-extractor-by-category-and-market.json](../workflows/youtube-trending-feed-extractor-by-category-and-market.json) (import link: `https://scraperfinder.com/n8n/youtube-trending-feed-extractor-by-category-and-market.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/youtube-trending-feed-extractor-by-category-and-market/
- Actor: https://apify.com/nimbryxo-studio/youtube-trending-feed-extractor-by-category
- Agent skill for the same Actor: https://scraperfinder.com/skills/youtube-trending-feed-extractor-by-category-and-market/

## Watch the Short

- [Your YouTube trend scan, in one sheet](https://www.youtube.com/shorts/IntXPE8numc)

## What it does

Scrape YouTube Charts and category hubs: 7 chart types across 68 markets plus global, Gaming trending/live, News sections, Sports, Learning and Courses, with exact views, likes, dates, tags and rank movement.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | charts | What to read. 'charts' uses YouTube's official music, trailer and podcast charts. 'hubs' uses YouTube's category pages such as Gaming trending, News, Sports, Learning and Courses. |
| `charts` | array | no | ["trendingVideos"] | One or more YouTube charts. Trending music videos is the official replacement for the retired general Trending page. |
| `categories` | array | no | ["gaming"] | One or more category pages. Gaming trending and Gaming live return up to 50 videos. News reads the selected news sections. |
| `newsSections` | array | no | ["top"] | Which News tabs to read. 'Top stories' is the main /news page; the other sections are direct news-destination feeds. Available sections vary by country. |
| `countries` | array | no | ["US"] | One or more markets. The 68 YouTube Charts markets are supported; 'global' is supported only for charts that publish a global ranking (top videos, top songs, top artists, Shorts… |
| `period` | string | no | daily | Daily or weekly ranking. Weekly-only charts automatically use weekly. Current-only charts such as Trending music videos and Trending movie trailers ignore this setting. |
| `date` | string | no |  | Historical chart date in YYYY-MM-DD format. Leave empty for the latest chart. Supported by Top music videos, Top songs, Top artists and Shorts songs; current-only charts ignore it. |
| `maxItems` | integer | no | 100 | Total data rows to return across all charts, categories and countries. |
| `maxItemsPerChart` | integer | no | 100 | Rows to take from each chart/country or category/country combination. Source ceilings still apply. |
| `includeVideoDetails` | boolean | no | true | Fetch exact lifetime views, likes, upload dates and descriptions for every video. YouTube category, tags, Shorts eligibility and family-safe flags are filled when YouTube's player… |
| `maxConcurrency` | integer | no | 5 | How many exact-detail requests may run in parallel. |
| `onlyNew` | boolean | no | false | Skip rows already emitted by a previous run with the same monitor name. |

1 more optional field on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "maxItemsPerChart": 3,
  "includeVideoDetails": false,
  "maxConcurrency": 3,
  "mode": "charts"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `sourceName` | Source |
| `title` | Title |
| `channelName` | Channel |
| `chartViewCount` | Chart Views |
| `viewCount` | Lifetime Views |
| `countryCode` | Country |
| `chartType` | Chart |
| `url` | URL |
| `status` | Status |

The full dataset has 61 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/youtube-trending-feed-extractor-by-category-and-market.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
