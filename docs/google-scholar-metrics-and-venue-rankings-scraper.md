# Google Scholar Metrics & Venue Rankings Scraper: free n8n workflow

A free n8n workflow that runs the [Google Scholar Metrics & Venue Rankings Scraper](https://apify.com/xyrelith-data/google-scholar-caselaw-metrics) Apify Actor and returns `rank`, `venue`, `title`, `h5Index`, `h5Median` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google Scholar metrics scraper
- Platform: Google Scholar
- Workflow file: [workflows/google-scholar-metrics-and-venue-rankings-scraper.json](../workflows/google-scholar-metrics-and-venue-rankings-scraper.json) (import link: `https://scraperfinder.com/n8n/google-scholar-metrics-and-venue-rankings-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-scholar-metrics-and-venue-rankings-scraper/
- Actor: https://apify.com/xyrelith-data/google-scholar-caselaw-metrics
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-scholar-metrics-and-venue-rankings-scraper/

## What it does

Export Google Scholar Metrics rankings by language, research category or subcategory, search publications by title, and collect the most-cited h5-core articles behind each venue with h5-index, h5-median, authors, years, citation counts and links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | topVenues | What to collect: top publications by language, category/subcategory rankings, publication search, or the h5-core articles for specific venues. |
| `language` | string | no | en | Language edition for the top-100 publication ranking (mode=topVenues). |
| `category` | string | no |  | Broad research area for category rankings (mode=categoryVenues). Ignored when a subcategory is selected. |
| `subcategory` | string | no |  | Optional subcategory for narrower rankings (mode=categoryVenues). Selecting one automatically uses its parent category. |
| `searchQueries` | array | no |  | Publication title keywords, abbreviated titles, or alternate titles to search in Scholar Metrics (mode=searchVenues). Each query returns up to 20 matching publications. |
| `venueIds` | array | no |  | Scholar Metrics venue IDs (for example H--JoiVp8x8J.2025) or any Scholar Metrics venue URL, such as the h5-index link from a ranking (mode=venueArticles). Duplicates are removed. |
| `maxItems` | integer | no | 100 | Maximum records per language, category, search query, or venue. Google shows up to 100 publications per language, 20 per category or search, and one row per h5-core article for a… |

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "topVenues"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.7:

| Field | Label |
|---|---|
| `rank` | Rank |
| `venue` | Venue |
| `title` | Article |
| `h5Index` | h5-index |
| `h5Median` | h5-median |
| `citations` | Citations |
| `year` | Year |
| `authors` | Authors |
| `metricsPeriod` | Metrics Period |
| `editionYear` | Edition |
| `category` | Category |
| `subcategory` | Subcategory |
| `articleUrl` | Article Link |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-scholar-metrics-and-venue-rankings-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
