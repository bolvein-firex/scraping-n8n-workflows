# YouTube Community Posts, Polls & Comments Scraper: free n8n workflow

A free n8n workflow that runs the [YouTube Community Posts, Polls & Comments Scraper](https://apify.com/dataspryva/youtube-community-tab-post-and-poll-scraper) Apify Actor and returns `channelName`, `contentText`, `publishedAt`, `likeCount`, `commentCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: YouTube community posts, polls scraper
- Platform: YouTube
- Workflow file: [workflows/youtube-community-tab-post-and-poll-scraper.json](../workflows/youtube-community-tab-post-and-poll-scraper.json) (import link: `https://scraperfinder.com/n8n/youtube-community-tab-post-and-poll-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/youtube-community-tab-post-and-poll-scraper/
- Actor: https://apify.com/dataspryva/youtube-community-tab-post-and-poll-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/youtube-community-tab-post-and-poll-scraper/

## Watch the Short

- [Turn channel posts into a planning sheet](https://www.youtube.com/shorts/1C7fkD7-Irg)

## What it does

Scrape YouTube Community-tab posts, polls, quizzes, images, videos, playlists and reposts from any channel, or fetch exact post details and comment threads by URL or ID.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | channelPosts | Choose channel posts, one post per URL/ID, or comments from post URLs/IDs. |
| `urls` | array | no |  | Channel URLs, @handles or channel IDs when mode=channelPosts. Post URLs or post IDs when mode=postDetails/postComments. |
| `maxPosts` | integer | no | 100 | Maximum posts per channel, or per run in the post modes. The run also accepts at most this many channel/post inputs. YouTube exposes at most 200 posts per channel. |
| `postTypes` | array | no | [] | In channelPosts mode, only return these post types. Leave empty to include every type. The post modes return the post URLs/IDs you give them. |
| `keyword` | string | no |  | In channelPosts mode, only keep posts whose text contains this phrase. Case-insensitive. Leave empty for all posts. |
| `publishedAfter` | string | no |  | In channelPosts mode, keep posts published on or after this date. Uses YouTube's exact publish date, so details are fetched when set. |
| `publishedBefore` | string | no |  | In channelPosts mode, keep posts published on or before this date. Uses YouTube's exact publish date, so details are fetched when set. |
| `includeDetails` | boolean | no | true | In channelPosts mode, fill the exact publish date, exact like count, comment count and a 3-comment preview. Adds one detail and one comment request per post. |
| `includeComments` | boolean | no | false | Return comment threads on each post (up to Maximum comments) in channelPosts and postDetails modes. postComments always returns comments. |
| `maxComments` | integer | no | 100 | Maximum top-level comments to keep per post when comments are included. Replies are counted separately. |
| `includeReplies` | boolean | no | false | Also fetch replies under each comment when comments are included. |
| `maxRepliesPerComment` | integer | no | 10 | Maximum replies to keep per comment when replies are included. |

3 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "urls": [
    "https://www.youtube.com/@MrBeast"
  ],
  "maxPosts": 25,
  "includeDetails": false,
  "keyword": "coffee shop",
  "maxComments": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPosts` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `postId` | Post ID |
| `postType` | Type |
| `channelName` | Channel |
| `contentText` | Text |
| `publishedAt` | Published |
| `likeCount` | Likes |
| `commentCount` | Comments |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `postId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/youtube-community-tab-post-and-poll-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
