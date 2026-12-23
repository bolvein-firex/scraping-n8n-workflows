# X Post, Reply & Engaged Audience Lookup by Link or ID: free n8n workflow

A free n8n workflow that runs the [X Post, Reply & Engaged Audience Lookup by Link or ID](https://apify.com/vexaloom-labs/x-post-reply-and-profile-lookup-by-link-or-id) Apify Actor and returns `text`, `author.username`, `createdAt`, `likeCount`, `viewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: X post, reply
- Platform: X
- Workflow file: [workflows/x-post-reply-and-profile-lookup-by-link-or-id.json](../workflows/x-post-reply-and-profile-lookup-by-link-or-id.json) (import link: `https://scraperfinder.com/n8n/x-post-reply-and-profile-lookup-by-link-or-id.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/x-post-reply-and-profile-lookup-by-link-or-id/
- Actor: https://apify.com/vexaloom-labs/x-post-reply-and-profile-lookup-by-link-or-id
- Agent skill for the same Actor: https://scraperfinder.com/skills/x-post-reply-and-profile-lookup-by-link-or-id/

## Watch the Short

- [See client posts, metrics, and reply trails](https://www.youtube.com/shorts/KNhmHdh3ySA)

## What it does

Resolve X post links or IDs into text, author, media, polls, quoted/parent posts, metrics, replies, quotes and retweeters, or merge repliers, quote authors and reposters into one deduplicated audience. Handles return public profile data.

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
| `includeAudience` | boolean | no | false | Add one row per unique account that replied to, quoted or reposted any requested post, plus optional person-to-post rows. |
| `engagementTypes` | array | no | ["reply","quote","retweet"] | Which public engagement types feed the audience rows when the audience export is on. |
| `maxPeoplePerTweet` | integer | no | 250 | Stop collecting each selected engagement type after this many unique people for a post (1-1000). |
| `maxUniquePeople` | integer | no | 1000 | Global cap after merging the same account across posts and engagement types (1-5000). |
| `includeAudienceEdges` | boolean | no | true | Add one engagement row per person, post and engagement type, with reply or quote text and timestamps. Turn off for a compact people-only table. |

7 more optional fields on the Actor's Input tab.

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

Columns from the Actor's dataset schema, build 1.0.3:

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

The full dataset has 10 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/x-post-reply-and-profile-lookup-by-link-or-id.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
