# Reddit User Karma & Post History Extractor: free n8n workflow

A free n8n workflow that runs the [Reddit User Karma & Post History Extractor](https://apify.com/xyrelith-data/reddit-user-karma-and-post-history-extractor) Apify Actor and returns `username`, `title`, `body`, `subreddit_prefixed`, `score` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Reddit user karma scraper
- Platform: Reddit
- Workflow file: [workflows/reddit-user-karma-and-post-history-extractor.json](../workflows/reddit-user-karma-and-post-history-extractor.json) (import link: `https://scraperfinder.com/n8n/reddit-user-karma-and-post-history-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/reddit-user-karma-and-post-history-extractor/
- Actor: https://apify.com/xyrelith-data/reddit-user-karma-and-post-history-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/reddit-user-karma-and-post-history-extractor/

## What it does

Scrape Reddit user profiles and post history: karma, account age, bio, avatar, banner, active communities, posts and comments with scores, flair, awards, media and filtering.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `usernames` | array | no |  | List of Reddit usernames to scrape. Accepts bare names (spez), u/ prefixed (u/spez) or profile URLs. |
| `includeProfileInfo` | boolean | no | true | Emit a user_profile record with archive-wide post/comment/total karma, archived post/comment counts, first/last activity dates, profile bio/avatar/banner where the archive or… |
| `sections` | array | no | ["posts"] | Which parts of the user's history to scrape. Overview returns posts and comments merged newest-first (or by the selected sort). |
| `maxPosts` | integer | no | 100 | Maximum number of matching posts to emit per user. |
| `maxComments` | integer | no | 100 | Maximum number of matching comments to emit per user. |
| `sort` | string | no | newest | Newest or oldest first by creation time. Top ranks the fetched items by score (the archive itself only sorts by date, so this is a ranking within the most recent items up to the… |
| `timeFilter` | string | no | all | Only keep posts/comments created within this rolling window (UTC). Applied as a date window for every sort; an explicit 'postedAfter' later than the window wins. |
| `includeNSFW` | boolean | no | false | Include NSFW posts in the user's history. |
| `onlyWithFlair` | boolean | no | false | Keep only posts that have a link flair set. Has no effect on comments (comments don't carry link flair). |
| `subreddits` | array | no |  | Only keep posts/comments made in these subreddits (case-insensitive). Accepts bare names (python), r/ prefixed (r/python), or subreddit URLs. |
| `keyword` | string | no |  | Only keep posts/comments whose title, self-text or comment body contains this text (case-insensitive substring match). Leave empty to disable. |
| `titleContains` | string | no |  | Only keep posts whose title contains this text (case-insensitive substring match). Has no effect on comments. Leave empty to keep all titles. |

25 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "usernames": [
    "spez"
  ],
  "maxPosts": 25,
  "maxComments": 3,
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPosts` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.1.1:

| Field | Label |
|---|---|
| `dataType` | Data Type |
| `username` | Username |
| `title` | Title |
| `body` | Body |
| `subreddit_prefixed` | Subreddit prefixed |
| `score` | Score |
| `num_comments` | Num comments |
| `url` | Url |
| `created_at` | Created at |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/reddit-user-karma-and-post-history-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
