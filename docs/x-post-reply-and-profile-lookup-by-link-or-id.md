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

Resolve X post links or IDs into text, author, media, polls, quoted/parent posts, metrics, replies and reposters, or merge repliers and reposters into one deduplicated audience. Handles return public profile data.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `tweetUrls` | array | no |  | Paste the posts you want to collect. Provide at least one post link, post ID, x.com/i/web/status link, twitter.com link, profile link or bare handle (a profile input returns that… |
| `includeReplies` | boolean | no | true | Collect the replies X shows in the logged-out conversation, de-duplicated by reply ID. X exposes only part of a conversation to logged-out visitors; deeper public replies come… |
| `maxReplies` | integer | no | 20 | How many replies to collect for each post (0-500). X shows only a bounded part of a conversation to logged-out visitors, so large threads return fewer. |
| `includeRetweeters` | boolean | no | false | Collect the accounts that reposted each requested post from X's public repost list. The list can be incomplete and may not match the post's repost counter. |
| `maxRetweeters` | integer | no | 50 | How many reposting accounts to collect for each post (0-500). |
| `includeAudience` | boolean | no | false | Add one row per unique account that replied to or reposted any requested post, plus optional person-to-post rows. |
| `engagementTypes` | array | no | ["reply","quote","retweet"] | Which public engagement types feed the audience rows when the audience export is on. Quote authors require login on X and are currently not collected. |
| `maxPeoplePerTweet` | integer | no | 250 | Stop collecting each selected engagement type after this many unique people for a post (1-1000). |
| `maxUniquePeople` | integer | no | 1000 | Global cap after merging the same account across posts and engagement types (1-5000). |
| `includeAudienceEdges` | boolean | no | true | Add one engagement row per person, post and engagement type, with reply text and timestamps. Turn off for a compact people-only table. |
| `includeProfileDetails` | boolean | no | false | Attach a bounded public profile snapshot (bio, followers, verification) to audience person rows using X's public profile lookup. |
| `maxProfileLookups` | integer | no | 100 | Maximum unique people to enrich when profile enrichment is on (1-500). |

5 more optional fields on the Actor's Input tab.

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
