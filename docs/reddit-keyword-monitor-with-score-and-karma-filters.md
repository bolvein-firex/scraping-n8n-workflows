# Reddit Keyword Monitor with Score & Karma Filters: free n8n workflow

A free n8n workflow that runs the [Reddit Keyword Monitor with Score & Karma Filters](https://apify.com/xyrelith-data/reddit-keyword-monitor-with-score-and-karma) Apify Actor and returns `search_term`, `title`, `author`, `subreddit_prefixed`, `score` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Reddit keyword monitor
- Platform: Reddit
- Workflow file: [workflows/reddit-keyword-monitor-with-score-and-karma-filters.json](../workflows/reddit-keyword-monitor-with-score-and-karma-filters.json) (import link: `https://scraperfinder.com/n8n/reddit-keyword-monitor-with-score-and-karma-filters.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/reddit-keyword-monitor-with-score-and-karma-filters/
- Actor: https://apify.com/xyrelith-data/reddit-keyword-monitor-with-score-and-karma
- Agent skill for the same Actor: https://scraperfinder.com/skills/reddit-keyword-monitor-with-score-and-karma-filters/

## What it does

Monitor Reddit keywords across subreddits, posts and comments. Get matches, scores, authors, live counters, thread expansion and archive fallback with optional discovery.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `keywords` | array | no |  | List of keywords to search for on Reddit. Each keyword is searched separately and every result is tagged with search_term. |
| `postUrls` | array | no |  | Optional list of Reddit post or comment URLs (or bare post IDs). Each post is fetched from the archive, and its full comment thread is included when "Include post comments" is on. |
| `searchPosts` | boolean | no | true | Include posts in the keyword search results. Unscoped searches read Reddit's live search page; scoped searches use the Arctic Shift archive. |
| `searchComments` | boolean | no | false | Include comments in the keyword search results. Unscoped searches read Reddit's live comment search; scoped searches use the Arctic Shift archive. |
| `searchCommunities` | boolean | no | false | Include subreddits in the keyword search results. Unscoped searches read Reddit's live community search and return full community data from the archive. |
| `searchUsers` | boolean | no | false | Include Reddit accounts that match the keyword in the username. Unscoped searches read Reddit's live people search and return karma breakdowns from the archive. |
| `autoDiscoverSubreddits` | boolean | no | true | When no community scope is set, also find the communities most relevant to each keyword and search inside them. |
| `maxSubreddits` | integer | no | 10 | How many related communities to search when auto-discovery is on (1-50). |
| `withinCommunity` | string | no |  | Restrict the keyword search to specific subreddits. Accepts a bare name (developers), r/developers, a full subreddit URL, or a comma-separated list (developers,programming). |
| `sort` | string | no | relevance | How the matched results are ranked. Relevance keeps Reddit's search ranking; New is newest-first; Top, Hot and Comment count rank the retrieved matches. |
| `timeFilter` | string | no | all | Limit results to a recent creation window. Applied to every sort, unlike Reddit's own UI where it only affects Top. |
| `resultLimit` | integer | no | 100 | Maximum number of posts to return for each keyword (1-1000). Reddit's global search exposes roughly 300 matches per sort order; auto-discovered communities fill larger requests. |

41 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "keywords": [
    "machine learning"
  ],
  "withinCommunity": "MachineLearning",
  "resultLimit": 3,
  "maxItems": 3,
  "maxComments": 25,
  "maxCommentsPerPost": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxComments` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `dataType` | Data Type |
| `search_term` | Search term |
| `title` | Title |
| `author` | Author |
| `subreddit_prefixed` | Subreddit prefixed |
| `score` | Score |
| `num_comments` | Num comments |
| `url` | Url |
| `created_at` | Created at |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/reddit-keyword-monitor-with-score-and-karma-filters.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
