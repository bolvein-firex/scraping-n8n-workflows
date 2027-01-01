# Facebook Keyword Search for Videos, Hashtag Posts & Places: free n8n workflow

A free n8n workflow that runs the [Facebook Keyword Search for Videos, Hashtag Posts & Places](https://apify.com/xyrelith-data/fb-keyword-search-scraper) Apify Actor and returns `name`, `caption`, `text`, `publishDate`, `viewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Facebook keyword search
- Platform: Facebook
- Workflow file: [workflows/facebook-keyword-search-for-videos-hashtag-posts-and-places.json](../workflows/facebook-keyword-search-for-videos-hashtag-posts-and-places.json) (import link: `https://scraperfinder.com/n8n/facebook-keyword-search-for-videos-hashtag-posts-and-places.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/facebook-keyword-search-for-videos-hashtag-posts-and-places/
- Actor: https://apify.com/xyrelith-data/fb-keyword-search-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/facebook-keyword-search-for-videos-hashtag-posts-and-places/

## What it does

Search public Facebook videos, hashtag posts and Pages/places by keyword without login. Returns captions, engagement, addresses, phones, ratings, review counts and coordinates.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | videos | Which public Facebook surface to search. |
| `searchTerms` | array | no |  | Keywords or hashtags to search. One search per term. (mode=videos, posts, places) |
| `startUrls` | array | no |  | Facebook search, post, video or place URLs to read directly. (mode=urls) |
| `maxItems` | integer | no | 50 | Total result cap across all search terms and URLs. |
| `maxItemsPerTerm` | integer | no | 30 | Per-term result cap across all variants of one search term. |
| `requireSearchTerm` | boolean | no | false | Keep only rows whose text, name, category or hashtag contains every word of the search term. |
| `minViews` | integer | no | 0 | Drop videos below this view count. (mode=videos) |
| `postSourceType` | string | no | any | Keep posts/videos from Pages, profiles or groups when Facebook exposes the author type. (mode=posts, videos) |
| `sortBy` | string | no | relevance | Relevance uses Facebook search order; recent asks Facebook for the newest videos and sorts results by publish date. (mode=videos) |
| `dateFilter` | string | no | any | Keep only videos/posts published within this window when a publish date is exposed. (mode=posts, videos) |
| `location` | string | no |  | City or country added to the search phrase for Places and Videos, e.g. London. |
| `expandHashtags` | boolean | no | false | For posts, also read up to three hashtags found in the first matching post to find more public posts. Adds requests. (mode=posts) |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchTerms": [
    "coffee"
  ],
  "maxItems": 25,
  "maxItemsPerTerm": 3,
  "mode": "videos",
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.6:

| Field | Label |
|---|---|
| `name` | Place |
| `caption` | Video caption |
| `text` | Post text |
| `publishDate` | Published |
| `viewCount` | Views |
| `url` | URL |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/facebook-keyword-search-for-videos-hashtag-posts-and-places.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
