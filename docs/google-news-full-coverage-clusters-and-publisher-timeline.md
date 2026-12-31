# Google News Full Coverage Clusters & Publisher Timeline: free n8n workflow

A free n8n workflow that runs the [Google News Full Coverage Clusters & Publisher Timeline](https://apify.com/xyrelith-data/google-news-full-coverage) Apify Actor and returns `storyHeadline`, `publisher`, `publishedAt`, `coverageSection`, `sourceCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google News full coverage clusters
- Platform: Google News
- Workflow file: [workflows/google-news-full-coverage-clusters-and-publisher-timeline.json](../workflows/google-news-full-coverage-clusters-and-publisher-timeline.json) (import link: `https://scraperfinder.com/n8n/google-news-full-coverage-clusters-and-publisher-timeline.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-news-full-coverage-clusters-and-publisher-timeline/
- Actor: https://apify.com/xyrelith-data/google-news-full-coverage
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-news-full-coverage-clusters-and-publisher-timeline/

## What it does

Read Google News Full Coverage story clusters with every coverage group, publisher, decoded article URL, exact publish time, thumbnail, source count, top publishers and a monitored timeline of new articles.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | sections | What to discover. `sections` reads Google News topic/home pages and expands each story's Full Coverage page. |
| `edition` | string | no | US:en | Google News edition. Country and language travel together. Story IDs are edition-specific. |
| `sections` | array | no | ["topStories"] | Google News sections to read: topStories, us, world, business, technology, entertainment, sports, science, health. `topStories` reads the front page; the rest read topic pages. |
| `keywords` | array | no | [] | Google News RSS search queries. Supports Google News search operators such as quotes, OR, -term, site:, intitle:, when:1d, when:7d, after:, before:. |
| `storyUrls` | array | no | [] | Google News Full Coverage URLs or story tokens, e.g. `https://news.google.com/stories/CAAq...`. Paste one or more. |
| `coverageSections` | array | no | [] | Optional filter for Full Coverage groups: Top news, All coverage, From the region, Opinion, Fact check, FAQ, Timeline, Posts on X, Personal perspective, In-depth, For context… |
| `maxStories` | integer | no | 20 | Maximum story clusters to process across all selected sections, keywords or URLs. |
| `maxArticlesPerStory` | integer | no | 10 | Maximum article rows emitted per cluster. Story statistics still describe the whole cluster Google served. |
| `maxItems` | integer | no | 100 | Hard cap on dataset rows. |
| `trackNewArticles` | boolean | no | false | Compare each cluster with the previous run and add `isNew`, `firstSeenAt` and `storyNewArticleCount`. |
| `resetTracking` | boolean | no | false | Forget previously seen articles for the clusters processed in this run, then treat every article as new. |
| `decodePublisherUrls` | boolean | no | true | Resolve Google News RSS links to the original publisher URL in keyword mode. Full Coverage pages already expose original URLs. |

Starter input (edit it in **Configure input**):

```json
{
  "maxStories": 1,
  "maxArticlesPerStory": 2,
  "maxItems": 25,
  "mode": "sections"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.6:

| Field | Label |
|---|---|
| `storyHeadline` | Story Headline |
| `publisher` | Publisher |
| `publishedAt` | Published At |
| `coverageSection` | Coverage Section |
| `sourceCount` | Source Count |
| `storyUrl` | Story Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-news-full-coverage-clusters-and-publisher-timeline.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
