# Get-in-IT Jobs & Employer Directory Scraper: free n8n workflow

A free n8n workflow that runs the [Get-in-IT Jobs & Employer Directory Scraper](https://apify.com/crawlyth-forge/get-in-it-jobs-and-employer-directory-scraper) Apify Actor and returns `title`, `companyName`, `primaryLocation`, `careerFields`, `homeOffice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Get-in-IT jobs scraper
- Platform: Get-in-IT
- Workflow file: [workflows/get-in-it-jobs-and-employer-directory-scraper.json](../workflows/get-in-it-jobs-and-employer-directory-scraper.json) (import link: `https://scraperfinder.com/n8n/get-in-it-jobs-and-employer-directory-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/get-in-it-jobs-and-employer-directory-scraper/
- Actor: https://apify.com/crawlyth-forge/get-in-it-jobs-and-employer-directory-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/get-in-it-jobs-and-employer-directory-scraper/

## What it does

Pull German IT job listings from get-in-it.de by career field, degree, state or keyword, fetch full job postings with salary and requirements, or browse the employer directory with full company profiles.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `careerFields` | array | no | [] | Filter jobs by one or more IT career fields (mode=search). Leave empty for all career fields; select several to match ANY of them. |
| `studySubjects` | array | no | [] | Filter jobs by the study subject(s) they target (mode=search). Leave empty for all subjects; select several to match ANY of them. |
| `degrees` | array | no | [] | Filter jobs by required degree level(s) (mode=search). Leave empty for all levels; select several to match ANY of them. |
| `states` | array | no | [] | Filter jobs (mode=search) or companies (mode=companies) by one or more German federal states. Leave empty for all states; select several to match ANY of them. |
| `cities` | array | no | [] | Only jobs (mode=search) or companies (mode=companies) within `radiusKm` of one or more German cities. Enter city names as shown on get-in-it.de, e.g. Berlin, München, Köln. |
| `radiusKm` | integer | no | 25 | Search radius around each selected city (mode=search or mode=companies; used only when `cities` is set). |
| `branches` | array | no | [] | Filter companies by one or more industries (mode=companies). Leave empty for all industries; select several to match ANY of them. |
| `companySizes` | array | no | [] | Filter companies by size category (mode=companies). Leave empty for all sizes; select several to match ANY of them. |
| `keyword` | string | no |  | mode=search: only keep jobs matching every word of this text against title, company name, location, or career field (case-insensitive). |
| `homeOfficeOnly` | boolean | no | false | Only keep jobs that offer home-office / remote work (mode=search). |
| `companyIds` | array | no | [] | mode=search: only keep jobs from these employers' numeric company IDs (matches ANY of the listed IDs). |

3 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "careerFields": [
    "anwendungsentwicklung"
  ],
  "maxItems": 25,
  "mode": "search",
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `title` | Title |
| `companyName` | Company Name |
| `primaryLocation` | Primary Location |
| `careerFields` | Career Fields |
| `homeOffice` | Home Office |
| `jobUrl` | Job Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/get-in-it-jobs-and-employer-directory-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
