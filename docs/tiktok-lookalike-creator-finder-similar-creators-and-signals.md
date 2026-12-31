# TikTok Lookalike Creator Finder: Similar Creators & Signals: free n8n workflow

A free n8n workflow that runs the [TikTok Lookalike Creator Finder: Similar Creators & Signals](https://apify.com/xyrelith-data/tiktok-lookalike-creator-finder) Apify Actor and returns `rank`, `username`, `nickname`, `similarityScore`, `followers` and more as clean, deduped rows for Google Sheets or your next node.

- Job: TikTok lookalike creator
- Platform: TikTok
- Workflow file: [workflows/tiktok-lookalike-creator-finder-similar-creators-and-signals.json](../workflows/tiktok-lookalike-creator-finder-similar-creators-and-signals.json) (import link: `https://scraperfinder.com/n8n/tiktok-lookalike-creator-finder-similar-creators-and-signals.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/tiktok-lookalike-creator-finder-similar-creators-and-signals/
- Actor: https://apify.com/xyrelith-data/tiktok-lookalike-creator-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/tiktok-lookalike-creator-finder-similar-creators-and-signals/

## What it does

Find TikTok creators similar to any seed account by walking TikTok's own related-video recommendations plus hashtag and sound co-occurrence, with shared-signal evidence, scores, audience stats and recent engagement.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `seedCreators` | array | yes |  | TikTok creators to find lookalikes for. Paste handles (@khaby.lame), profile URLs or video URLs. One per line; duplicates are removed. |
| `depth` | string | no | 1 | 1 = creators TikTok recommends beside the seed's videos, plus creators posting under the seed's hashtags and sounds. |
| `maxCreators` | integer | no | 50 | Total ranked creators in the dataset, best match first. |
| `videosPerSeed` | integer | no | 3 | How many of each seed's recent videos to load for TikTok's related-video list. More videos give broader evidence and take longer. |
| `secondHopCandidates` | integer | no | 5 | Used only with depth 2: how many of the strongest first-hop creators to expand into a second hop. |
| `includeRelatedVideos` | boolean | no | true | Walk the related-video list TikTok shows beside each seed video. This is the strongest signal. |
| `includeHashtagSignals` | boolean | no | true | Read the public videos under the seed's most-used niche hashtags and add their authors as candidates. |
| `hashtagsPerSeed` | integer | no | 3 | How many of the seed's most-used niche hashtags to read. Generic tags such as #fyp and #viral are ignored. |
| `includeSoundSignals` | boolean | no | true | Read the public videos under the seed's most-used sounds and add their authors as candidates. |
| `soundsPerSeed` | integer | no | 2 | How many of the seed's most-used sounds to read. |
| `includeCreatorProfiles` | boolean | no | true | Open the strongest candidate profiles to fill region, account language, join date, bio link, seller flag and exact bio. Turn off for the fastest run. |
| `maxProfileEnrichments` | integer | no | 20 | How many top candidates get recent videos and (when enabled) a profile visit. Set 0 to return only discovery data. |

9 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "seedCreators": [
    "https://www.tiktok.com/@brynn_ann/video/7715903247201996045"
  ],
  "maxCreators": 3,
  "videosPerSeed": 1,
  "secondHopCandidates": 1,
  "includeRelatedVideos": false,
  "hashtagsPerSeed": 1,
  "includeSoundSignals": false,
  "soundsPerSeed": 1,
  "includeCreatorProfiles": false,
  "maxProfileEnrichments": 0
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 1.0.12:

| Field | Label |
|---|---|
| `rank` | Rank |
| `username` | Username |
| `nickname` | Name |
| `similarityScore` | Score |
| `followers` | Followers |
| `videoCount` | Videos |
| `language` | Language |
| `region` | Region |
| `lastUploadAt` | Last upload |
| `matchReason` | Why it matched |
| `profileUrl` | Profile |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/tiktok-lookalike-creator-finder-similar-creators-and-signals.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
