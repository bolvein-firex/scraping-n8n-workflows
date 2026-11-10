# X Post, Reply & Profile Lookup by Link or ID: free n8n workflow

A free n8n workflow that runs the [X Post, Reply & Profile Lookup by Link or ID](https://apify.com/vexaloom-labs/x-post-reply-and-profile-lookup-by-link-or-id) Apify Actor and returns `text`, `author.username`, `createdAt`, `likeCount`, `viewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: X post, reply
- Platform: Twitter
- Workflow file: [workflows/x-post-reply-and-profile-lookup-by-link-or-id.json](../workflows/x-post-reply-and-profile-lookup-by-link-or-id.json) (raw: `https://raw.githubusercontent.com/bolvein-firex/scraping-n8n-workflows/main/workflows/x-post-reply-and-profile-lookup-by-link-or-id.json`)
- Actor: https://apify.com/vexaloom-labs/x-post-reply-and-profile-lookup-by-link-or-id
- Agent skill for the same Actor: https://github.com/bolvein-firex/scraping-skills/blob/main/skills/x-post-reply-and-profile-lookup-by-link-or-id/SKILL.md

## What it does

Resolve X post links or IDs into text, author, media, polls, quoted/parent posts, engagement metrics and replies, or resolve a handle into that account's public profile.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `tweetUrls` | array | yes |  | Paste the posts you want to collect. You can also paste post IDs, x.com/i/web/status links, twitter.com links, profile links or bare handles (a profile input returns that… |
| `includeReplies` | boolean | no | true | Collect the replies X shows for each post, walked forward from the post's publication time. |
| `maxReplies` | integer | no | 20 | How many replies to collect for each post (0-500). Posts with very large threads may return fewer because X does not expose every reply to logged-out visitors. |
| `includeQuotes` | boolean | no | false | Collect the posts that quote each requested post, with their text, author and engagement counts. |
| `maxQuotes` | integer | no | 50 | How many quote posts to collect for each requested post (0-500). |
| `includeRetweeters` | boolean | no | false | Collect the handles of accounts that reposted each requested post. X only exposes a search-index sample of visible reposts, so this is an approximate, recent-biased list. |
| `maxRetweeters` | integer | no | 50 | How many retweeter handles to collect for each post (0-500). |
| `includeQuotedTweet` | boolean | no | true | When a collected post quotes another post, attach the quoted post's text, author and metrics. |
| `includeParentTweet` | boolean | no | true | When a collected post is a reply, attach the post it answers under parentTweet. |
| `includeThreadAncestors` | boolean | no | false | When a requested post is a reply, walk up to 10 posts back to the start of the thread and attach them under threadAncestors (root first). |
| `includeMedia` | boolean | no | true | Include image links, video links and video variants for each post. |
| `includeAuthorProfile` | boolean | no | true | Attach the author's public profile details (followers, bio, verification) to every post, reply and quote row under author and authorProfile. |

Starter input (edit it in **Configure input**):

```json
{
  "tweetUrls": [
    "https://x.com/NASA/status/2107095768821576019"
  ],
  "maxReplies": 3
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `text` | Text |
| `author.username` | Author.username |
| `createdAt` | Created At |
| `likeCount` | Like Count |
| `retweetCount` | Retweet Count |
| `replyCount` | Reply Count |
| `viewCount` | View Count |
| `url` | Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://raw.githubusercontent.com/bolvein-firex/scraping-n8n-workflows/main/workflows/x-post-reply-and-profile-lookup-by-link-or-id.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
