# SimplyHired Job Search & Salary Parser: free n8n workflow

A free n8n workflow that runs the [SimplyHired Job Search & Salary Parser](https://apify.com/dataspryva/simplyhired-job-search-and-salary-parser) Apify Actor and returns `title`, `company`, `salary`, `salaryMin`, `salaryMax` and more as clean, deduped rows for Google Sheets or your next node.

- Job: SimplyHired job search
- Platform: SimplyHired
- Workflow file: [workflows/simplyhired-job-search-and-salary-parser.json](../workflows/simplyhired-job-search-and-salary-parser.json) (import link: `https://scraperfinder.com/n8n/simplyhired-job-search-and-salary-parser.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/simplyhired-job-search-and-salary-parser/
- Actor: https://apify.com/dataspryva/simplyhired-job-search-and-salary-parser
- Agent skill for the same Actor: https://scraperfinder.com/skills/simplyhired-job-search-and-salary-parser/

## Watch the Short

- [Stop copying job salaries by hand](https://www.youtube.com/shorts/2DgY4KaZdxE)

## What it does

Search SimplyHired in 23 countries by keyword, location, pay, job type, remote work and skills — with parsed salaries, full descriptions, coordinates and company details for every job.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch: search jobs on SimplyHired, or scrape specific SimplyHired URLs you already have. |
| `searchQueries` | array | no | [] | One or more job titles, skills, or keywords. Each entry runs as its own search, e.g. `registered nurse` or `python developer, remote`. Ignored when Search URLs are provided. |
| `searchUrls` | array | no | [] | Full SimplyHired search URLs, including any filters and a country domain (e.g. `https://www.simplyhired.co.uk/search?q=nurse&l=London`). |
| `jobUrls` | array | no | [] | SimplyHired job URLs (`https://www.simplyhired.com/job/...`) or search URLs to scrape directly. Job IDs may also be pasted on their own. |
| `location` | string | no |  | City, state, ZIP code, or `remote`. Leave empty to search nationwide (mode=search). |
| `country` | string | no | united-states | Which SimplyHired site to search (mode=search). Choose the country that matches your location. |
| `radius` | string | no |  | Distance around the location (mode=search). Only applies when a location is set. |
| `sortBy` | string | no | relevance | Order of the search results (mode=search). |
| `datePosted` | string | no |  | Only include jobs added within this window (mode=search). |
| `employmentType` | string | no |  | Filter by employment type (mode=search). |
| `minSalary` | integer | no | 0 | Only jobs with pay at or above this amount, in the local currency of the selected country (e.g. 100000 = $100,000 a year on the US site). Leave 0 for no filter. |
| `remoteType` | string | no |  | Filter by remote work arrangement (mode=search). |

6 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "software engineer"
  ],
  "location": "New York",
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `title` | Title |
| `company` | Company |
| `location` | Location |
| `salary` | Salary |
| `salaryMin` | Salary Min |
| `salaryMax` | Salary Max |
| `salaryCurrency` | Salary Currency |
| `employmentType` | Employment Type |
| `remoteType` | Remote Type |
| `datePosted` | Date Posted |
| `jobUrl` | Job Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/simplyhired-job-search-and-salary-parser.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
