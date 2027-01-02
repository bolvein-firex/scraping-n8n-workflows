# Reddit Activity Stats & Posting Trends: free n8n workflow

A free n8n workflow that runs the [Reddit Activity Stats & Posting Trends](https://apify.com/xyrelith-data/reddit-activity-stats) Apify Actor and returns `entity`, `metric`, `periodStart`, `periodEnd`, `count` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Reddit activity stats
- Platform: Reddit
- Workflow file: [workflows/reddit-activity-stats-and-posting-trends.json](../workflows/reddit-activity-stats-and-posting-trends.json) (import link: `https://scraperfinder.com/n8n/reddit-activity-stats-and-posting-trends.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/reddit-activity-stats-and-posting-trends/
- Actor: https://apify.com/xyrelith-data/reddit-activity-stats
- Agent skill for the same Actor: https://scraperfinder.com/skills/reddit-activity-stats-and-posting-trends/

## What it does

Track Reddit community activity: posts, comments, scores, growth, weekday/hour heatmaps, subscriber changes and optional wiki pages. Supports subreddit and user scopes with historical backfill.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | activityTimeline | Choose a statistics mode: an activity timeline, a posting-times heatmap, a contributor leaderboard, an author footprint, or community profiles. |
| `subreddits` | array | no |  | Communities to analyse. Accepts bare names (python), r/ names (r/python) or full Reddit URLs. Used by timeline, posting-times heatmap, top contributors and community profile modes. |
| `usernames` | array | no |  | Reddit authors to analyse. Accepts bare names (spez), u/ names (u/spez) or profile URLs. Used by timeline, posting-times heatmap and author footprint modes. |
| `granularity` | string | no | month | Size of each timeline point. Weekly points start on Monday (UTC); monthly and yearly points start at the first day of the period. |
| `contentType` | string | no | both | Count posts, comments or both. In the posting-times heatmap it chooses which cells to build; in top contributors and author footprint this is also the ranking metric. |
| `keyword` | string | no |  | Only count posts whose title/body matches the keyword, or comments whose body matches it. Works in timeline, heatmap, top contributors and author footprint. |
| `dateFrom` | string | no |  | Start of the range in YYYY-MM-DD. Empty means 12 months ago for timelines and leaderboards, 90 days ago for posting-times heatmaps, or 2005-01-01 for author footprints. |
| `dateTo` | string | no |  | End of the range in YYYY-MM-DD (inclusive). Empty means today. |
| `includeScores` | boolean | no | false | Add one row per period with the sum of archived post scores (postScore) and comment scores (commentScore). Counting rows separately keeps every row chart-ready. |
| `includeSubscriberTrend` | boolean | no | false | Add a subscribers metric per period for each subreddit. Values are the archive's average subscriber count for the bucket. |
| `includeSubscriberGrowth` | boolean | no | false | Add a subscriberChange metric per period for each subreddit: the net subscriber change from the previous period. Negative values mean the community lost subscribers. |
| `includeRules` | boolean | no | true | Attach every archived moderator rule (name, description, kind, priority and violation reason) to each community profile. |

4 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "subreddits": [
    "python"
  ],
  "contentType": "posts",
  "maxItems": 25,
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `entity` | Entity |
| `metric` | Metric |
| `periodStart` | Period Start |
| `periodEnd` | Period End |
| `count` | Count |

The full dataset has 11 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/reddit-activity-stats-and-posting-trends.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
