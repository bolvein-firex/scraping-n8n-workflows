# TikTok Explore Feed Trending Post Scraper: free n8n workflow

A free n8n workflow that runs the [TikTok Explore Feed Trending Post Scraper](https://apify.com/nimbryxo-studio/tiktok-explore-feed-trending-post-scraper) Apify Actor and returns `rank`, `marketRegion`, `playCount`, `likeCount`, `playsPerHour` and more as clean, deduped rows for Google Sheets or your next node.

- Job: TikTok explore feed trending post scraper
- Platform: TikTok
- Workflow file: [workflows/tiktok-explore-feed-trending-post-scraper.json](../workflows/tiktok-explore-feed-trending-post-scraper.json) (import link: `https://scraperfinder.com/n8n/tiktok-explore-feed-trending-post-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/tiktok-explore-feed-trending-post-scraper/
- Actor: https://apify.com/nimbryxo-studio/tiktok-explore-feed-trending-post-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/tiktok-explore-feed-trending-post-scraper/

## Watch the Short

- [Catch the food trend before the planning meeting](https://www.youtube.com/shorts/EfkUb9StRys)

## What it does

Collect TikTok Explore posts by category without cookies: HTTP-first polling, 21 categories, country egress, filters, transcripts, post-detail enrichment and stable Key-Value Store media rehosting.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `categories` | array | yes | ["All"] | Categories to collect. Accepts names, numeric IDs, or legacy {id,name} objects. All=120; topics 100-119: Anime & Comics, Shows, Beauty Care, Games, Comedy, Daily Life, Family… |
| `maxItemsPerCategory` | integer | no | 3 | Hard cap on emitted posts per category. The cap is applied before any page is pushed, so a 30-item page never overshoots. |
| `maxItems` | integer | no |  | Legacy alias for maxItemsPerCategory. It is used when maxItemsPerCategory is absent or exactly the default 3; an explicitly non-default maxItemsPerCategory wins. |
| `categoryId` | integer | no |  | Legacy shorthand for one category. It replaces the categories list. 100-120 are accepted; 123 maps to 120; other values are skipped with a warning. |
| `autoDiscoverCategories` | boolean | no | false | When true, an empty or All-only selection expands to all 21 verified Explore categories. If specific categories are selected, the missing categories are appended. |
| `countries` | array | no | [] | Optional ISO 3166-1 alpha-2 markets. Empty means the actor's current egress and no proxy. Each selected country uses a per-country Apify proxy (AUTO first, residential only after… |
| `country` | string | no |  | Single-country shorthand. Ignored when countries is non-empty. |
| `postedWithin` | string | no | any | Client-side filter on createTime relative to the run start. |
| `minViews` | integer | no | 0 | Drop posts with fewer playCount views. Missing stats fail a positive threshold. |
| `minLikes` | integer | no | 0 | Drop posts with fewer likes. Missing stats fail a positive threshold. |
| `minComments` | integer | no | 0 | Drop posts with fewer comments. Missing stats fail a positive threshold. |
| `minShares` | integer | no | 0 | Drop posts with fewer shares. Missing stats fail a positive threshold. |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "rehostVideo": false,
  "categories": [
    "All"
  ],
  "maxItems": 50
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 50, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.2.1:

| Field | Label |
|---|---|
| `rank` | Rank |
| `marketRegion` | Market |
| `categoryName` | Category |
| `categoryId` | Category ID |
| `itemCategoryName` | Item Category |
| `feedType` | Feed Type |
| `postId` | Post ID |
| `caption` | Caption |
| `playCount` | Plays |
| `likeCount` | Likes |
| `engagementRate` | Engagement Rate |
| `ageHours` | Age (hours) |
| `playsPerHour` | Plays / Hour |
| `createdAt` | Created At |
| `postUrl` | Post URL |
| `mediaRehosted` | Media Rehosted |
| `mediaRehostedAll` | All Media Rehosted |
| `rehostStatus` | Rehost Status |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `postUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/tiktok-explore-feed-trending-post-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
