# Lemon8 Category, Creator, Post & Comment Scraper: free n8n workflow

A free n8n workflow that runs the [Lemon8 Category, Creator, Post & Comment Scraper](https://apify.com/crawlyth-forge/lemon8-scraper) Apify Actor and returns `title`, `authorHandle`, `region`, `likeCount`, `publishTime` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Lemon8 category, creator, post scraper
- Platform: Lemon8
- Workflow file: [workflows/lemon8-category-creator-post-and-comment-scraper.json](../workflows/lemon8-category-creator-post-and-comment-scraper.json) (import link: `https://scraperfinder.com/n8n/lemon8-category-creator-post-and-comment-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/lemon8-category-creator-post-and-comment-scraper/
- Actor: https://apify.com/crawlyth-forge/lemon8-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/lemon8-category-creator-post-and-comment-scraper/

## What it does

Scrape Lemon8 category trend feeds, creator profiles, post details, comments and hashtag topic pages across regions. Returns posts, creators, media URLs and engagement counts without login.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | category | What to collect. Each mode uses its own source list below. |
| `region` | string | no | us | Lemon8 regional storefront. Feeds, search, topics and post content differ by region. |
| `categories` | array | no | ["beauty"] | Category slugs or feed URLs. Verified values: foryou, food, beauty, fashion, home, travel, health, wellness, fitness, relationship, pet, photography, cars, outdoors, reading… |
| `searchQueries` | array | no | [] | Keywords searched on Lemon8, for example skincare routine or fall outfits. |
| `creators` | array | no | [] | Handles such as @lemon8_us or full profile URLs. Returns the profile plus its post list. |
| `postUrls` | array | no | [] | Full post links, @handle/postId values, or bare numeric post IDs. Bare IDs are resolved through Lemon8's public redirect. |
| `topics` | array | no | [] | Hashtag names such as #beautyfinds, numeric topic IDs, or full topic URLs. |
| `maxItems` | integer | no | 50 | Hard limit for post rows (category, search, creators, posts, topics) or comment rows (comments). Creator and topic profile rows are additional. |
| `maxItemsPerSource` | integer | no | 0 | Limit per category, keyword, creator, post or topic. Use 0 for no separate limit. |
| `minLikes` | integer | no | 0 | Drop posts below this like count. Comments are not filtered. |
| `publishedAfter` | string | no |  | Keep posts published on or after this date (YYYY-MM-DD). Feed, profile and topic cards are opened for their publish date when this filter is set. |
| `publishedBefore` | string | no |  | Keep posts published on or before this date (YYYY-MM-DD). |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "includeDetails": false,
  "rehostMedia": false,
  "mode": "category"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.4:

| Field | Label |
|---|---|
| `dataType` | Data Type |
| `title` | Title |
| `authorHandle` | Author Handle |
| `region` | Region |
| `likeCount` | Like Count |
| `publishTime` | Publish Time |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/lemon8-category-creator-post-and-comment-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
