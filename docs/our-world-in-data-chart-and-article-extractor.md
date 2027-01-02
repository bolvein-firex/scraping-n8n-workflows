# Our World in Data Charts, CDC WONDER & CO2 Data: free n8n workflow

A free n8n workflow that runs the [Our World in Data Charts, CDC WONDER & CO2 Data](https://apify.com/nimbryxo-studio/our-world-in-data-chart-and-article-extractor) Apify Actor and returns `title`, `authors`, `publishedAt`, `articleUrl`, `chartSlug` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Our world in data charts, CDC WONDER
- Platform: Our
- Workflow file: [workflows/our-world-in-data-chart-and-article-extractor.json](../workflows/our-world-in-data-chart-and-article-extractor.json) (import link: `https://scraperfinder.com/n8n/our-world-in-data-chart-and-article-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/our-world-in-data-chart-and-article-extractor/
- Actor: https://apify.com/nimbryxo-studio/our-world-in-data-chart-and-article-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/our-world-in-data-chart-and-article-extractor/

## Watch the Short

- [Your country research brief, sourced in one sheet](https://www.youtube.com/shorts/xuD__9J05do)

## What it does

Search Our World in Data articles and charts and download full chart datasets, plus CDC WONDER US mortality and natality statistics, Carbon Monitor daily CO2 emissions, and World Bank, Eurostat, WHO and IMF indicator series.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | articles | Choose what to collect. |
| `searchQuery` | string | no |  | Keyword search. Used by articles mode and chart catalog mode, and as a country-name search in countries mode when no country list is set. |
| `topic` | string | no |  | Restrict articles (and chart catalog results) to one OWID topic tag. |
| `author` | string | no |  | Restrict articles to one OWID author. |
| `articleType` | string | no | editorial | Which page types articles mode may return. 'Editorial' covers articles, data insights, announcements and topic pages; 'All' also includes profiles and featured visualizations. |
| `sortBy` | string | no | newest | Order of article records. |
| `dateFrom` | string | no |  | Only articles published on or after this date (YYYY-MM-DD). |
| `dateTo` | string | no |  | Only articles published on or before this date (YYYY-MM-DD). |
| `includeContent` | boolean | no | false | Add OWID's full text to each article record (larger output). |
| `includeArticleDetails` | boolean | no | false | Visit each selected article page to fill related charts and any missing page metadata. Slower; off by default. |
| `chartSlug` | string | no |  | A Grapher slug or full URL, e.g. 'life-expectancy' or the URL of that chart. |
| `chartSlugs` | array | no | [] | Several chart slugs/URLs for chartDataBulk mode. |

9 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "climate change",
  "chartSlug": "life-expectancy",
  "mode": "articles",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.1.1:

| Field | Label |
|---|---|
| `title` | Title |
| `authors` | Authors |
| `publishedAt` | Published At |
| `articleUrl` | Article Url |
| `chartSlug` | Chart Slug |
| `countryName` | Country Name |
| `source` | Source |
| `indicatorId` | Indicator Id |
| `indicatorCode` | Indicator Code |
| `country` | Country |
| `sector` | Sector |
| `value` | Value |
| `date` | Date |
| `year` | Year |

The full dataset has 13 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/our-world-in-data-chart-and-article-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
