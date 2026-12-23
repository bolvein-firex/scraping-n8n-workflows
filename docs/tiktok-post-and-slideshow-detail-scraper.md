# TikTok Post & Slideshow Detail Scraper: free n8n workflow

A free n8n workflow that runs the [TikTok Post & Slideshow Detail Scraper](https://apify.com/nimbryxo-studio/tiktok-post-and-slideshow-detail-scraper) Apify Actor and returns `postUrl`, `caption`, `playCount`, `likeCount`, `commentCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: TikTok post scraper
- Platform: TikTok
- Workflow file: [workflows/tiktok-post-and-slideshow-detail-scraper.json](../workflows/tiktok-post-and-slideshow-detail-scraper.json) (import link: `https://scraperfinder.com/n8n/tiktok-post-and-slideshow-detail-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/tiktok-post-and-slideshow-detail-scraper/
- Actor: https://apify.com/nimbryxo-studio/tiktok-post-and-slideshow-detail-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/tiktok-post-and-slideshow-detail-scraper/

## Watch the Short

- [Track rival TikTok posts without the scroll](https://www.youtube.com/shorts/ec-4Qn_JBjI)

## What it does

Scrape TikTok posts, profiles, and comment threads by URL or ID: engagement stats, author snapshot, music, slideshow images, hashtags, mentions, signed media, and replies. No cookies or proxy setup required.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | posts | What to scrape: individual posts, a profile's newest posts, or comment threads on posts. |
| `postUrls` | array | no |  | TikTok video/photo URLs, /v/ share links, embed links, vm.tiktok.com or vt.tiktok.com short links, or bare numeric post IDs. Duplicates are scraped once. |
| `postIds` | array | no |  | Numeric TikTok post IDs (15-20 digits). Use this instead of, or in addition to, postUrls. |
| `profiles` | array | no |  | TikTok usernames (@handle), profile URLs, or bare handles. Profiles mode returns up to 500 newest posts per profile; comments mode can use them as comment targets. |
| `maxItems` | integer | no | 100 | Global cap on output rows. Posts mode counts posts; profiles mode counts posts; comments mode counts comments and replies. Status rows do not count. |
| `maxDetail` | integer | no | 50 | How many posts get the slower page/detail enrichment (caption language, collect/repost counts, video tracks). Remaining posts use the fast embed record. |
| `maxCommentsPerPost` | integer | no | 100 | Maximum comments plus replies to keep for each post in comments mode, or to attach to each post when Include comments is on. |
| `includeReplies` | boolean | no | false | Fetch the reply thread under each root comment and include replies with their parent. |
| `includeComments` | boolean | no | false | In posts/profiles mode, attach a comments array to each post. In comments mode, emit root comment rows (comments mode enables this automatically when both comment toggles are off). |
| `proxyConfiguration` | object | no |  | Optional. Leave empty to run directly; a proxy is not required. The actor falls back to an Apify datacenter proxy on a block signal. |
| `includeMediaUrls` | boolean | no | true | Include signed video, cover, music, and slideshow image URLs plus mediaUrlExpiresAt. They typically expire in about 48 hours. |
| `validateMediaUrls` | boolean | no | false | Check the main media URL with a GET Range request (TikTok's CDN rejects HEAD) and add mediaUrlAccessible. Adds latency. |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "postUrls": [
    "https://www.tiktok.com/@khaby.lame/video/7574844184952081686"
  ],
  "maxItems": 25,
  "maxDetail": 1,
  "maxCommentsPerPost": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `postId` | Post ID |
| `postUrl` | Post URL |
| `postType` | Type |
| `caption` | Caption |
| `createdAt` | Created At |
| `playCount` | Plays |
| `likeCount` | Likes |
| `commentCount` | Comments |
| `shareCount` | Shares |
| `author` | Author |
| `source` | Source |

The full dataset has 12 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `postUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/tiktok-post-and-slideshow-detail-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
