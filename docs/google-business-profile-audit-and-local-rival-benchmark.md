# Google Business Profile Audit & Local Rival Benchmark: free n8n workflow

A free n8n workflow that runs the [Google Business Profile Audit & Local Rival Benchmark](https://apify.com/crawlyth-forge/google-business-profile-audit) Apify Actor and returns `name`, `primaryKeyword`, `score`, `rating`, `reviewsCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google business profile audit
- Platform: Google
- Workflow file: [workflows/google-business-profile-audit-and-local-rival-benchmark.json](../workflows/google-business-profile-audit-and-local-rival-benchmark.json) (import link: `https://scraperfinder.com/n8n/google-business-profile-audit-and-local-rival-benchmark.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-business-profile-audit-and-local-rival-benchmark/
- Actor: https://apify.com/crawlyth-forge/google-business-profile-audit
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-business-profile-audit-and-local-rival-benchmark/

## What it does

Audit a Google Business Profile against the live local results for a keyword. Scores profile, media, review and visibility gaps, measures 30/90-day review velocity and owner replies, and returns peer benchmarks and prioritised fixes. Cookieless, no browser, no API key.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | business | Find the business by name + city, or audit exact Google Maps place links/IDs. |
| `businessName` | string | no | Joe's Pizza | Exact business name to find (mode=business). Example: Joe's Pizza. |
| `city` | string | no | New York | City, neighbourhood or address used to find the business (mode=business). |
| `placeUrls` | array | no | [] | Maps place URLs, Place IDs (ChIJ...), feature IDs (0x...:0x...), CIDs, or maps.app.goo.gl share links (mode=place). |
| `primaryKeyword` | string | no | pizza | The search a customer would use near the business (e.g. pizza, emergency plumber, dentist). Empty uses the primary category. |
| `competitorCount` | integer | no | 5 | Top N live Google Maps results for the keyword near the business, excluding the business itself and other branches of the same brand. 0 disables competitor discovery. |
| `includeCompetitors` | boolean | no | true | Run the keyword search and benchmark against the live local results. |
| `includeCompetitorRecords` | boolean | no | true | When on, each benchmarked competitor is a separate dataset row with its own checklist and score. Off keeps only the audit row with the benchmark table. |
| `includeClosedCompetitors` | boolean | no | false | Keep places Google marks permanently closed in the benchmark. |
| `maxReviewsPerBusiness` | integer | no | 180 | Newest-first review sample per business. The walk stops at this cap or once the 90-day window is covered, whichever comes first. More reviews improve velocity and reply accuracy. |
| `includePosts` | boolean | no | true | Read the visible owner updates, offers and events and score the latest post date. |
| `maxPostsPerBusiness` | integer | no | 3 | How many recent owner posts to include per business in the row. |

6 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "competitorCount": 1,
  "maxReviewsPerBusiness": 50,
  "maxPostsPerBusiness": 2,
  "includeMediaBreakdown": false,
  "includePhotoOwnerSplit": false,
  "maxItems": 25,
  "mode": "business"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `name` | Business |
| `primaryKeyword` | Keyword |
| `keywordRank` | Rank |
| `score` | Score |
| `grade` | Grade |
| `coverage` | Coverage |
| `rating` | Rating |
| `reviewsCount` | Reviews |
| `reviewVelocity30d` | Reviews / 30d |
| `ownerReplyRate` | Reply rate |
| `photoCount` | Photos |
| `latestPostAt` | Latest Post At |
| `benchmark.competitorMedianScore` | Peer median score |
| `mapsUrl` | Maps URL |

The full dataset has 6 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-business-profile-audit-and-local-rival-benchmark.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
