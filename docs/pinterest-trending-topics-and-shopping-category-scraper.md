# Pinterest Search Demand & Keyword Insights: free n8n workflow

A free n8n workflow that runs the [Pinterest Search Demand & Keyword Insights](https://apify.com/vexaloom-labs/pinterest-trending-topics-and-shopping-category) Apify Actor and returns `term`, `title`, `name`, `region`, `rank` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Pinterest search demand
- Platform: Pinterest
- Workflow file: [workflows/pinterest-trending-topics-and-shopping-category-scraper.json](../workflows/pinterest-trending-topics-and-shopping-category-scraper.json) (import link: `https://scraperfinder.com/n8n/pinterest-trending-topics-and-shopping-category-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/pinterest-trending-topics-and-shopping-category-scraper/
- Actor: https://apify.com/vexaloom-labs/pinterest-trending-topics-and-shopping-category
- Agent skill for the same Actor: https://scraperfinder.com/skills/pinterest-trending-topics-and-shopping-category-scraper/

## Watch the Short

- [Your Pinterest topics are already ranked](https://www.youtube.com/shorts/14Wbs-96RPg)

## What it does

Collect Pinterest's public trending searches and keyword research for 26 markets: interest over time, US forecasts, related terms, audience demographics, images, suggestions, seasonal moments, plus featured, editorial and shopping trend data.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | trendingSearches | Choose a Pinterest Trends dataset. |
| `region` | string | no | US | Pinterest Trends market. Combined codes such as `GB+IE` cover Pinterest's published regional groups. |
| `trendType` | string | no | topMonthly | Trending list to collect (mode=trendingSearches). |
| `lookbackWindow` | string | no | 30D | Comparison window used by Pinterest for trending searches (mode=trendingSearches). |
| `endDate` | string | no |  | Historical end date in `YYYY-MM-DD` format. Leave empty for Pinterest's latest available date (mode=trendingSearches, keywordResearch, shoppingCategories, shoppingMetrics). |
| `interest` | string | no | all | Pinterest interest filter for trending searches (mode=trendingSearches). |
| `moment` | string | no | all | Pinterest seasonal moment filter for trending searches (mode=trendingSearches). |
| `keywordsToInclude` | array | no | [] | Only keep trending searches containing at least one of these words (mode=trendingSearches). |
| `keywordsToExclude` | array | no | [] | Drop trending searches containing any of these words (mode=trendingSearches). |
| `ageGroup` | string | no | all | Pinterest audience age filter for trending searches and keyword research. |
| `gender` | string | no | all | Pinterest audience gender filter for trending searches and keyword research. |
| `keywords` | array | no | [] | Terms to research (mode=keywordResearch). Leave empty to use Pinterest's current top trending searches. |

10 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "trendingSearches"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `term` | Term |
| `title` | Title |
| `name` | Name |
| `region` | Region |
| `trendType` | Trend Type |
| `rank` | Rank |
| `weekOverWeekChange` | Week Over Week Change |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/pinterest-trending-topics-and-shopping-category-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
