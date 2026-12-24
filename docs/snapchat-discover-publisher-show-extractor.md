# Snapchat Discover Publisher Show Extractor: free n8n workflow

A free n8n workflow that runs the [Snapchat Discover Publisher Show Extractor](https://apify.com/nimbryxo-studio/snapchat-discover-publisher-show-extractor) Apify Actor and returns `thumbnailUrl`, `publishedAt`, `videoTrackUrl`, `creator`, `previewSnap` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Snapchat discover publisher show scraper
- Platform: Snapchat
- Workflow file: [workflows/snapchat-discover-publisher-show-extractor.json](../workflows/snapchat-discover-publisher-show-extractor.json) (import link: `https://scraperfinder.com/n8n/snapchat-discover-publisher-show-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/snapchat-discover-publisher-show-extractor/
- Actor: https://apify.com/nimbryxo-studio/snapchat-discover-publisher-show-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/snapchat-discover-publisher-show-extractor/

## Watch the Short

- [Track Discover shows without copying tabs](https://www.youtube.com/shorts/sKAG0of-EC4)

## What it does

Collect Snapchat's public Discover feed, publisher and show profiles, complete season episode history, and episode media without a Snapchat login.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | discover | What to collect: the current Discover feed, publisher/show profiles, or individual episode URLs. |
| `maxStories` | integer | no | 50 | Maximum dataset records this run may push. In Discover mode this counts stories; in the other modes it counts publisher or episode records. |
| `country` | string | no | US | ISO 3166-1 alpha-2 country context used for the Discover feed and episode requests. Availability is set by Snapchat and some publishers are region-restricted. |
| `locale` | string | no | en-US | Language and region hint for the Discover feed, for example en-US or de-DE. Snapchat decides which stories match. |
| `storyTypes` | string | no | all | (mode=discover) Keep every story, only publisher shows, only public user stories, or only publisher stories. |
| `publisherUrlsOrIds` | array | no | [] | (mode=byPublisher) Publisher or show page URLs (snapchat.com/p/), story.snapchat.com links, or bare businessProfileId UUIDs. |
| `episodeUrls` | array | no | [] | (mode=byEpisodeUrl) Episode page URLs of the form snapchat.com/p//. Each URL returns one episode record with its snap list and playable HLS URL. |
| `includeEpisodes` | boolean | no | false | (mode=byPublisher) Fetch every season's full episode history instead of only the 13-14 episodes embedded in the page. Adds one request per 50 episodes and respects the episode cap. |
| `maxEpisodesPerPublisher` | integer | no | 100 | (mode=byPublisher with includeEpisodes) Maximum episodes collected across all seasons of one publisher. |
| `includeEpisodeMedia` | boolean | no | false | (mode=byPublisher) Fetch each episode's snap list and HLS video URL. Adds one request per episode; off by default. |
| `proxyConfiguration` | object | no |  | Optional advanced override. The actor works without a proxy; set this only if you want to route requests through a specific Apify Proxy configuration. |

Starter input (edit it in **Configure input**):

```json
{
  "maxStories": 20,
  "maxEpisodesPerPublisher": 10
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's README (Output section), build 1.0.2:

| Field | Label |
|---|---|
| `thumbnailUrl` | Thumbnail Url |
| `publishedAt` | Published At |
| `videoTrackUrl` | Video Track Url |
| `creator` | Creator |
| `previewSnap` | Preview Snap |
| `totalSnaps` | Total Snaps |
| `websiteUrl` | Website Url |
| `declaredEpisodeCount` | Declared Episode Count |
| `latestEpisodes` | Latest Episodes |
| `status` | Status |
| `message` | Message |

The full dataset has 3 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `websiteUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/snapchat-discover-publisher-show-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
