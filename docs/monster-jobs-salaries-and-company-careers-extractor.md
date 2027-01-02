# Monster Jobs, Salaries & Company Careers Extractor: free n8n workflow

A free n8n workflow that runs the [Monster Jobs, Salaries & Company Careers Extractor](https://apify.com/crawlyth-forge/monster-jobs-search-and-company-scraper) Apify Actor and returns `title`, `company`, `salaryMin`, `salaryMax`, `salaryCurrency` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Monster jobs, salaries scraper
- Platform: Monster
- Workflow file: [workflows/monster-jobs-salaries-and-company-careers-extractor.json](../workflows/monster-jobs-salaries-and-company-careers-extractor.json) (import link: `https://scraperfinder.com/n8n/monster-jobs-salaries-and-company-careers-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/monster-jobs-salaries-and-company-careers-extractor/
- Actor: https://apify.com/crawlyth-forge/monster-jobs-search-and-company-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/monster-jobs-salaries-and-company-careers-extractor/

## What it does

Search Monster job postings by keyword and location, pull every open role at a company, or fetch full job details with salary, remote status, skills, benefits, provider and apply links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to scrape. Search needs a keyword; Company jobs needs a company name and a keyword; Search URLs and Job details accept pasted Monster links. |
| `searchQuery` | string | no | software engineer | Job title, skill or keyword. Used by the search and company-jobs modes. |
| `location` | string | no |  | City, state or ZIP code, e.g. Austin, TX. Leave empty for nationwide results. |
| `companyName` | string | no |  | Employer name filter, e.g. Google. Required in company-jobs mode and optional in search mode. |
| `searchUrls` | array | no | [] | One or more monster.com search result URLs. Job-detail URLs in this list are handled as details. |
| `jobUrls` | array | no | [] | Job detail links or UUIDs, e.g. `https://www.monster.com/job-openings/...--.` |
| `maxItems` | integer | no | 3 | Maximum number of job records to save. Monster's HTML search is walked page by page until this limit is reached. |
| `employmentTypes` | array | no | [] | Keep these employment types. Leave empty for all types. |
| `workplaceType` | string | no | any | Filter by remote, on-site or hybrid work when Monster publishes it. |
| `datePosted` | string | no | any | Keep jobs posted within this window. |
| `salaryMin` | integer | no | 0 | Keep jobs whose published salary reaches at least this amount. Jobs with no salary are excluded when this is set. |
| `salaryMax` | integer | no | 0 | Keep jobs whose published salary starts at or below this amount. Jobs with no salary are excluded when this is set. |

4 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "search",
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 3, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.10:

| Field | Label |
|---|---|
| `title` | Title |
| `company` | Company |
| `location` | Location |
| `salaryMin` | Salary Min |
| `salaryMax` | Salary Max |
| `salaryCurrency` | Salary Currency |
| `workplaceType` | Workplace Type |
| `datePosted` | Date Posted |
| `jobUrl` | Job Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/monster-jobs-salaries-and-company-careers-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
