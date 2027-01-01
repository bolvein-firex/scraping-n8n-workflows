# Meta Political Ad Spend Report Exporter: free n8n workflow

A free n8n workflow that runs the [Meta Political Ad Spend Report Exporter](https://apify.com/xyrelith-data/fb-ad-library-spend-report) Apify Actor and returns `countryCode`, `pageName`, `regionName`, `amountSpent`, `numberOfAds` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Meta political ad spend report exporter
- Platform: Meta
- Workflow file: [workflows/meta-political-ad-spend-report-exporter.json](../workflows/meta-political-ad-spend-report-exporter.json) (import link: `https://scraperfinder.com/n8n/meta-political-ad-spend-report-exporter.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/meta-political-ad-spend-report-exporter/
- Actor: https://apify.com/xyrelith-data/fb-ad-library-spend-report
- Agent skill for the same Actor: https://scraperfinder.com/skills/meta-political-ad-spend-report-exporter/

## What it does

Export Meta Ad Library Report totals, advertiser spending, regional spend and top search keywords for political and issue ads, without login.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | report | `report` returns the sections you select. `totals` returns only lifetime spend and ad totals, `advertisers` the spending leaderboard, `regions` spending by state/region with… |
| `countries` | array | no | ["US"] | One or more countries Meta publishes the Ad Library Report for. Each country returns its own totals, advertisers, regions and keywords. |
| `timeWindow` | string | no | last_day | Reporting window ending on the latest published day. Some EU countries publish only `all_dates`; the actor then uses that longer window and marks the row with `windowFallback`. |
| `reportEndDate` | string | no |  | Optional `YYYY-MM-DD` end date. Meta keeps only the seven most recent report dates; leave blank for the latest published date. |
| `sections` | array | no | ["totals","advertisers","regions","regionSpenders","keywords"] | Which report sections to return. Ignored by the focused modes, except that `regions` can add top spenders through `includeRegionSpenders`. |
| `advertiserFilter` | string | no |  | Only return advertisers whose Page name or disclaimer contains this text. Applies to advertiser and region-spender rows; leave blank for all advertisers. |
| `sortBy` | string | no | spend | Order of the advertiser leaderboard. `spend` uses Meta's amount spent, `ads` its number of ads in the Library. |
| `sortOrder` | string | no | desc | Descending puts the biggest spenders first; ascending reverses the order. |
| `maxItems` | integer | no | 5000 | Hard cap for each section in each country. Meta publishes about 2,800 US advertisers for a single day and tens of thousands for all dates, so pagination stops at this cap. |
| `regionSpenderLimit` | integer | no | 10 | How many of each region's highest-spending advertisers to return when the `regionSpenders` section is enabled. |
| `includeDeletedAdvertisers` | boolean | no | true | Keep advertisers whose Facebook Page has been deleted. The `isDeletedPage` field marks them. |
| `includeRegionSpenders` | boolean | no | true | When mode is `regions`, also return the highest-spending advertisers in each region. |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "sections": [
    "totals"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.5:

| Field | Label |
|---|---|
| `countryCode` | Country Code |
| `pageName` | Page Name |
| `regionName` | Region Name |
| `amountSpent` | Amount Spent |
| `currency` | Currency |
| `numberOfAds` | Number Of Ads |
| `reportDate` | Report Date |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/meta-political-ad-spend-report-exporter.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
