# Coursera Course & Specialization Catalog Scraper: free n8n workflow

A free n8n workflow that runs the [Coursera Course & Specialization Catalog Scraper](https://apify.com/nimbryxo-studio/coursera-course-and-specialization-catalog-scraper) Apify Actor and returns `name`, `partnerName`, `difficultyLevel`, `avgRating`, `learnerCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Coursera course scraper
- Platform: Coursera
- Workflow file: [workflows/coursera-course-and-specialization-catalog-scraper.json](../workflows/coursera-course-and-specialization-catalog-scraper.json) (import link: `https://scraperfinder.com/n8n/coursera-course-and-specialization-catalog-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/coursera-course-and-specialization-catalog-scraper/
- Actor: https://apify.com/nimbryxo-studio/coursera-course-and-specialization-catalog-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/coursera-course-and-specialization-catalog-scraper/

## Watch the Short

- [Stop copying course listings; pull the catalog](https://www.youtube.com/shorts/cgWw3sAeIOI)

## What it does

Search Coursera's course, specialization and credential catalog by keyword, category, partner or URL. Filter by level, duration, cost, language, subtitle, skills and tools; get ratings, skills, syllabus, instructors, enrollment, reviews and direct links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. `bySlug`, `byUrl` and `byIds` always return detail fields for the looked-up products. |
| `query` | string | no |  | Keyword search (mode=search, searchSpecializations). Optional narrowing keyword for byCategory and byPartner. |
| `startUrls` | array | no | [] | Course, specialization, professional certificate, guided project, degree or certificate page, or a Coursera search / courses URL. Search URLs are converted into catalog filters. |
| `slugs` | array | no | [] | Course or specialization slugs, e.g. `machine-learning`. A full Coursera URL is also accepted. |
| `productIds` | array | no | [] | Coursera product IDs such as `course~8UjeMk-mEeit4g4GsxE4dg` or `s12n~nOOfCDWeEeuiZgo2K4rorQ`. Bare course IDs are also accepted. |
| `productTypes` | array | no | [] | Limit results to these Coursera product types. Leave empty for every type. |
| `difficulties` | array | no | [] | Only include products at these difficulty levels. |
| `durations` | array | no | [] | Only include products in these duration bands. |
| `costs` | array | no | [] | Only include products with these cost labels. |
| `topics` | array | no | [] | Only include products in these subject areas (mode=byCategory requires at least one). |
| `languages` | array | no | [] | Only include products available in these content languages. |
| `subtitleLanguages` | array | no | [] | Only include products with subtitles in these languages. |

9 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "query": "machine learning",
  "productTypes": [
    "COURSE"
  ],
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `name` | Name |
| `partnerName` | Partner Name |
| `difficultyLevel` | Difficulty Level |
| `avgRating` | Avg Rating |
| `learnerCount` | Learner Count |
| `courseUrl` | Course Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/coursera-course-and-specialization-catalog-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
