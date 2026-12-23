# Snapchat Topic Spotlight Feed & Content Tag Extractor: free n8n workflow

A free n8n workflow that runs the [Snapchat Topic Spotlight Feed & Content Tag Extractor](https://apify.com/dataspryva/snapchat-topic-spotlight-feed-and-content-tag) Apify Actor and returns `creatorUsername`, `viewCount`, `uploadedAt`, `snapUrl` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Snapchat topic spotlight feed scraper
- Platform: Snapchat
- Workflow file: [workflows/snapchat-topic-spotlight-feed-and-content-tag-extractor.json](../workflows/snapchat-topic-spotlight-feed-and-content-tag-extractor.json) (import link: `https://scraperfinder.com/n8n/snapchat-topic-spotlight-feed-and-content-tag-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/snapchat-topic-spotlight-feed-and-content-tag-extractor/
- Actor: https://apify.com/dataspryva/snapchat-topic-spotlight-feed-and-content-tag
- Agent skill for the same Actor: https://scraperfinder.com/skills/snapchat-topic-spotlight-feed-and-content-tag-extractor/

## Watch the Short

- [Compare Snapchat creators without opening tabs](https://www.youtube.com/shorts/8X4vE4jUEWo)

## What it does

Collect Snapchat Spotlight videos from topic and hashtag pages plus the anonymous feed — creator, views, likes, shares, AI title/keywords, hashtags and S2I content tags, with keyword topic discovery.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | topicFeed | Choose what to collect: videos for topics/tags, topics for search keywords, or the current Spotlight feed. |
| `topics` | array | no | [] | Topic names, hashtags, or Snapchat URLs. Examples: food, #travel, `https://www.snapchat.com/tag/food,` `https://www.snapchat.com/topic/cappuccino-foam-technique.` |
| `maxResultsPerTopic` | integer | no | 50 | Maximum videos to keep for each topic after combining its topic/tag page with Explore results. Snapchat serves 19-32 videos per page and the combined pool is usually 40-54. |
| `includeRelatedTags` | boolean | no | true | Include Snapchat's scene-to-interest (S2I) tags for each video when the page provides them. Coverage is partial, so the field is omitted when unavailable. |
| `searchQueries` | array | no | [] | Keywords or phrases used to discover topics, such as coffee, new york, or taylor swift. |
| `maxTopicsPerQuery` | integer | no | 50 | Maximum topic rows to keep for each search query, including related topics when expansion is enabled. |
| `includeRelatedTopics` | boolean | no | false | Add one hop of related topics found on each discovered topic's topic, tag, or Explore page. This follows public page links; it does not recurse further. |
| `enrichVideos` | boolean | no | false | Visit each video's Spotlight page to fill missing AI title, comment/recommend counts, language, S2I tags and sound, and each creator's profile once for subscriberCount. |
| `maxItems` | integer | no | 1000 | Maximum rows to save across the whole run. |

Starter input (edit it in **Configure input**):

```json
{
  "topics": [
    "food"
  ],
  "maxResultsPerTopic": 3,
  "includeRelatedTags": false,
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `topicId` | Topic |
| `snapId` | Snap |
| `creatorUsername` | Creator |
| `viewCount` | Views |
| `uploadedAt` | Uploaded |
| `snapUrl` | Spotlight |

The full dataset has 46 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/snapchat-topic-spotlight-feed-and-content-tag-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
