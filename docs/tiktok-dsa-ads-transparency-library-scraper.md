# TikTok DSA Ads Transparency Library Scraper: free n8n workflow

A free n8n workflow that runs the [TikTok DSA Ads Transparency Library Scraper](https://apify.com/vexaloom-labs/tiktok-dsa-ads-transparency-library-scraper) Apify Actor and returns `source`, `advertiserName`, `adTitle`, `adImpressions`, `likeCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: TikTok DSA ads transparency library scraper
- Platform: TikTok
- Workflow file: [workflows/tiktok-dsa-ads-transparency-library-scraper.json](../workflows/tiktok-dsa-ads-transparency-library-scraper.json) (import link: `https://scraperfinder.com/n8n/tiktok-dsa-ads-transparency-library-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/tiktok-dsa-ads-transparency-library-scraper/
- Actor: https://apify.com/vexaloom-labs/tiktok-dsa-ads-transparency-library-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/tiktok-dsa-ads-transparency-library-scraper/

## Watch the Short

- [Scan TikTok ads before the client review](https://www.youtube.com/shorts/1UPfWnMYNCE)

## What it does

Search the TikTok DSA ad library in 33 European markets and the global Creative Center Top Ads. Get creatives, advertiser identity, dates, reach and targeting. No login, cookies or proxy setup.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | library | `library` = TikTok DSA Commercial Content Library (EU/EEA/UK/CH/TR). `creativeCenter` = global Top Ads inspiration feed. `both` = run both and label every row with `source`. |
| `keyword` | string | no |  | Search ads by keyword or advertiser name. Leave empty to browse recent ads in the selected region. (mode=library) |
| `advertiserName` | string | no |  | Exact advertiser name as shown in the library, e.g. `NIKE Retail B.V.`. If the exact search finds nothing, the actor retries it as a keyword. (mode=library) |
| `advertiserId` | string | no |  | Optional TikTok business ID (`adv_biz_ids`) to disambiguate an advertiser search. Use it with the exact advertiser name. (mode=library) |
| `adIds` | array | no | [] | Direct list of TikTok ad IDs. Skips search and opens each ad's detail page. (mode=library) |
| `startUrls` | array | no | [] | Paste TikTok library search or ad-detail URLs. Search URLs carry their own region, keyword/advertiser, dates and filters; detail URLs are read as ad IDs. (mode=library) |
| `region` | string | no | all | TikTok DSA library covers EU/EEA countries plus the UK, Switzerland and Turkey. `all` searches the union (capped by TikTok), so split regions for deeper runs. (mode=library) |
| `startDate` | string | no |  | Earliest last-shown date (`YYYY-MM-DD`). Default: one year ago. (mode=library) |
| `endDate` | string | no |  | Latest last-shown date (`YYYY-MM-DD`). Default: today. (mode=library) |
| `sortBy` | string | no | last_shown_date,desc | Result order. (mode=library) |
| `adType` | string | no | all | Filter by creative type. (mode=library) |
| `adStatus` | string | no | active | Active ads are still being shown; inactive ads have stopped. (mode=library) |

15 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "keyword": "Nike",
  "region": "DE",
  "includeDetails": false,
  "maxItems": 25,
  "ccSweep": false,
  "ccIncludeDetails": false
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `adId` | Ad ID |
| `source` | Source |
| `advertiserName` | Advertiser |
| `adTitle` | Ad caption/title |
| `adType` | Ad type |
| `adImpressions` | Unique users seen |
| `adStartDate` | First shown |
| `adEndDate` | Last shown |
| `ctr` | CTR |
| `likeCount` | Likes |
| `adUrl` | Ad URL |

The full dataset has 20 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/tiktok-dsa-ads-transparency-library-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
