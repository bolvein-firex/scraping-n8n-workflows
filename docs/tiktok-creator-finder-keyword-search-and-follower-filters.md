# TikTok Creator Finder — Keyword Search & Follower Filters: free n8n workflow

A free n8n workflow that runs the [TikTok Creator Finder — Keyword Search & Follower Filters](https://apify.com/xyrelith-data/tiktok-creator-search-scraper) Apify Actor and returns `rank`, `username`, `displayName`, `verified`, `followerCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: TikTok creator — keyword search
- Platform: TikTok
- Workflow file: [workflows/tiktok-creator-finder-keyword-search-and-follower-filters.json](../workflows/tiktok-creator-finder-keyword-search-and-follower-filters.json) (import link: `https://scraperfinder.com/n8n/tiktok-creator-finder-keyword-search-and-follower-filters.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/tiktok-creator-finder-keyword-search-and-follower-filters/
- Actor: https://apify.com/xyrelith-data/tiktok-creator-search-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/tiktok-creator-finder-keyword-search-and-follower-filters/

## What it does

Find TikTok creators for a keyword, niche or brand. Collects account cards, video authors and expanded searches, enriches public profiles, and returns follower, engagement, bio and matching-video evidence with filters.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `queries` | array | yes |  | Keywords, niches or brands to find creators for. A TikTok search URL with a q parameter is also accepted. Each query is searched independently. |
| `maxCreatorsPerQuery` | integer | no | 20 | Maximum creators to return for each query after filters. TikTok's search pool and the profile lookups limit how many can be collected from one keyword. |
| `maxSearchVideosPerQuery` | integer | no | 100 | How many TikTok search videos to scan per query while collecting their authors. Account cards are always read from the first page. |
| `includeAccountCards` | boolean | no | true | Collect the account cards TikTok shows at the top of general search results. These are usually the strongest keyword matches. |
| `includeVideoAuthors` | boolean | no | true | Collect the creators behind every matching search video, ranked by where their best video appeared. |
| `includeProfileDetails` | boolean | no | true | Open each creator's public profile to fill exact follower, following, likes and video counts, bio link, language, join date and account flags. |
| `enableExpansion` | boolean | no | true | Run extra searches built from the keyword's own results: TikTok's related searches and the most-used hashtags. Widens the creator pool but takes longer. |
| `expandWithRelatedSearches` | boolean | no | true | Expand with TikTok's suggestions for the keyword, such as longer or adjacent phrases. |
| `expandWithHashtags` | boolean | no | true | Expand with the hashtags most reused across the keyword's matching videos. |
| `maxExpansionQueriesPerQuery` | integer | no | 3 | Total extra searches per keyword, shared between related searches and hashtags. Set 0 to disable expansion. |
| `minFollowers` | integer | no |  | Keep creators with at least this many followers. Creators whose follower count cannot be read are dropped when this is set. |
| `maxFollowers` | integer | no |  | Keep creators with at most this many followers. Leave blank for no upper limit. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "queries": [
    "fitness coach"
  ],
  "maxCreatorsPerQuery": 25,
  "maxSearchVideosPerQuery": 15,
  "enableExpansion": false,
  "expandWithRelatedSearches": false,
  "expandWithHashtags": false,
  "maxExpansionQueriesPerQuery": 0
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxCreatorsPerQuery` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.16:

| Field | Label |
|---|---|
| `rank` | Rank |
| `username` | Username |
| `displayName` | Display Name |
| `verified` | Verified |
| `followerCount` | Followers |
| `heartCount` | Total Likes |
| `videoCount` | Videos |
| `matchingVideoCount` | Matching Videos |
| `profileUrl` | Profile URL |

The full dataset has 8 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/tiktok-creator-finder-keyword-search-and-follower-filters.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
