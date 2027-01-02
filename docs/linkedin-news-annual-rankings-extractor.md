# LinkedIn News Annual Rankings Extractor: free n8n workflow

A free n8n workflow that runs the [LinkedIn News Annual Rankings Extractor](https://apify.com/xyrelith-data/linkedin-annual-rankings-scraper) Apify Actor and returns `listName`, `year`, `edition`, `rank`, `entityName` and more as clean, deduped rows for Google Sheets or your next node.

- Job: LinkedIn news annual rankings scraper
- Platform: LinkedIn
- Workflow file: [workflows/linkedin-news-annual-rankings-extractor.json](../workflows/linkedin-news-annual-rankings-extractor.json) (import link: `https://scraperfinder.com/n8n/linkedin-news-annual-rankings-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/linkedin-news-annual-rankings-extractor/
- Actor: https://apify.com/xyrelith-data/linkedin-annual-rankings-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/linkedin-news-annual-rankings-extractor/

## What it does

Extract structured rows from LinkedIn News annual rankings — Top Companies, Top Startups, Top MBA and Top Colleges — with rank, LinkedIn page URL and slug, industry, locations, skills, job titles, headcount, funding and article metadata across country, metro and language editions.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | byUrls | What to fetch. |
| `articleUrls` | array | no | [] | LinkedIn News ranking article URLs. Accepts full linkedin.com/pulse/ links, with or without a country subdomain or tracking query. |
| `seedUrls` | array | no | [] | Optional starting URLs for discovery. Leave empty to use the built-in 2024-2026 seed registry. Cross-links to sibling editions are followed one hop. |
| `listFamilies` | array | no | [] | Restrict discovery to one or more ranking families. Leave empty for all families. |
| `years` | array | no | [] | Restrict discovery to one or more years. Leave empty for all available years. Structured lists are available for 2024-2026. |
| `countries` | array | no | [] | Restrict discovery to one or more country or regional editions. Leave empty for all editions. |
| `metroAreas` | array | no | [] | Restrict discovery to one or more city editions. Leave empty for all editions. |
| `maxArticles` | integer | no | 50 | Hard cap on articles fetched in any mode; discover and catalog also stop crawling when it is reached. |
| `maxItems` | integer | no | 500 | Hard cap on emitted dataset records. |

Starter input (edit it in **Configure input**):

```json
{
  "articleUrls": [
    "https://www.linkedin.com/pulse/linkedin-top-companies-2026-50-best-large-employers-grow-zupfe"
  ],
  "maxArticles": 1,
  "maxItems": 25,
  "mode": "byUrls"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.5:

| Field | Label |
|---|---|
| `listName` | List Name |
| `year` | Year |
| `edition` | Edition |
| `rank` | Rank |
| `entityName` | Entity Name |
| `industry` | Industry |
| `linkedinUrl` | Linkedin Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/linkedin-news-annual-rankings-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
