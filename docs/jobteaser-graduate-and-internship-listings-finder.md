# JobTeaser Graduate & Internship Listings Finder: free n8n workflow

A free n8n workflow that runs the [JobTeaser Graduate & Internship Listings Finder](https://apify.com/xyrelith-data/jobteaser-graduate-and-internship-listings-finder) Apify Actor and returns `title`, `companyName`, `locationText`, `contractText`, `publishedDateText` and more as clean, deduped rows for Google Sheets or your next node.

- Job: JobTeaser graduate
- Platform: JobTeaser
- Workflow file: [workflows/jobteaser-graduate-and-internship-listings-finder.json](../workflows/jobteaser-graduate-and-internship-listings-finder.json) (import link: `https://scraperfinder.com/n8n/jobteaser-graduate-and-internship-listings-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/jobteaser-graduate-and-internship-listings-finder/
- Actor: https://apify.com/xyrelith-data/jobteaser-graduate-and-internship-listings-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/jobteaser-graduate-and-internship-listings-finder/

## What it does

Search JobTeaser job and internship offers by keyword, category, location, or company, with contract type, experience level, and remote-work filters.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `searchQuery` | string | no | developer | Free-text query matched against job title, company and keywords (mode=search). |
| `jobCategory` | string | no |  | JobTeaser position category. |
| `location` | string | no |  | City, region or country, e.g. `Paris`, `Lyon`, `Germany`. |
| `companySlug` | string | no |  | JobTeaser company slug, e.g. `capgemini`, `ey-gmbh-co-kg-wirtschaftspruefungsgesellschaft`. |
| `jobUrls` | array | no | [] | Full JobTeaser job offer URLs, e.g. `https://www.jobteaser.com/en/job-offers/23281807-bdb4-4ec1-ad4c-8d50cff7efc9-capgemini-lead-data-engineer`. |
| `searchUrls` | array | no | [] | JobTeaser search or company listing URLs in any locale, e.g. `https://www.jobteaser.com/en/job-offers?q=developer`, `https://www.jobteaser.com/fr/job-offers?q=developpeur` or… |
| `contractType` | string | no |  | Only keep offers with this contract type. |
| `contractDurationMonths` | string | no |  | Maximum contract duration bucket. |
| `jobLocale` | string | no |  | Only keep offers published in this language. |
| `workExperienceCode` | string | no |  | Only keep offers for this experience level. |
| `studyLevel` | string | no |  | Only keep offers requiring this level of study. |

9 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "proxyConfiguration": {
    "useApifyProxy": true
  },
  "mode": "search",
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `title` | Title |
| `companyName` | Company Name |
| `locationText` | Location Text |
| `contractText` | Contract Text |
| `publishedDateText` | Published Date Text |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/jobteaser-graduate-and-internship-listings-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
