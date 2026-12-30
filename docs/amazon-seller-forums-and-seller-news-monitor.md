# Amazon Seller Forums & Seller News Monitor: free n8n workflow

A free n8n workflow that runs the [Amazon Seller Forums & Seller News Monitor](https://apify.com/crawlyth-forge/amazon-seller-forums-news-scraper) Apify Actor and returns `title`, `board`, `author`, `authorRole`, `viewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Amazon seller forums
- Platform: Amazon
- Workflow file: [workflows/amazon-seller-forums-and-seller-news-monitor.json](../workflows/amazon-seller-forums-and-seller-news-monitor.json) (import link: `https://scraperfinder.com/n8n/amazon-seller-forums-and-seller-news-monitor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/amazon-seller-forums-and-seller-news-monitor/
- Actor: https://apify.com/crawlyth-forge/amazon-seller-forums-news-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/amazon-seller-forums-and-seller-news-monitor/

## What it does

Export public Amazon Seller Forums discussions and official Seller News announcements from 21 marketplaces. Browse boards, search seller pain points, follow tags or exact threads, and capture views, votes, replies, accepted answers and Amazon staff responses without a login.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | browse | How to find threads: browse a board or feed, full-text search, follow a tag, read exact thread URLs/IDs, or read the official Seller News board. |
| `region` | string | no | US | Amazon marketplace whose Seller Forums to read. Thread URLs in mode=threadUrls override this per URL. |
| `board` | string | no | all | Forum category to browse or to narrow a search/tag query. Ignored by mode=sellerNews. |
| `searchQuery` | string | no |  | Keywords for mode=search, at least 3 characters (e.g. `suspension appeal`, `FBA inbound`, `referral fee`). |
| `threadUrls` | array | no | [] | Exact threads for mode=threadUrls. Accepts full sellercentral.amazon.* forum URLs or bare thread UUIDs. |
| `tags` | array | no | [] | Tags for mode=tag. Accepts localized tag names (e.g. `FBA`, `Fees`, `Suspension`) or amzn1.spce.tag.* IDs. |
| `sortBy` | string | no | lastActivityTime | Order of the browse/search/tag feed. |
| `dateRange` | string | no | pastMonth | Server-side window on thread activity. Custom createdAfter/createdBefore bounds override it. |
| `createdAfter` | string | no |  | Optional lower bound on thread creation date. ISO format, e.g. `2026-01-01` or `2026-01-01T00:00:00Z`. |
| `createdBefore` | string | no |  | Optional upper bound on thread creation date. ISO format, e.g. `2026-06-30`. |
| `minReplies` | integer | no |  | Drop threads with fewer replies than this. |
| `minVotes` | integer | no |  | Drop threads with a lower vote count than this. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "browse",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.8:

| Field | Label |
|---|---|
| `title` | Title |
| `board` | Board |
| `author` | Author |
| `authorRole` | Author Role |
| `createdAt` | Created At |
| `replyCount` | Reply Count |
| `viewCount` | View Count |
| `voteCount` | Vote Count |
| `hasAcceptedAnswer` | Has Accepted Answer |
| `url` | Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/amazon-seller-forums-and-seller-news-monitor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
