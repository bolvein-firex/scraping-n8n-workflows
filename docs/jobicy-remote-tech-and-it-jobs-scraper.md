# Jobicy Remote Tech and IT Jobs Scraper: free n8n workflow

A free n8n workflow that runs the [Jobicy Remote Tech and IT Jobs Scraper](https://apify.com/nimbryxo-studio/jobicy-remote-tech-and-it-jobs-scraper) Apify Actor and returns `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Jobicy remote tech scraper
- Platform: Jobicy
- Workflow file: [workflows/jobicy-remote-tech-and-it-jobs-scraper.json](../workflows/jobicy-remote-tech-and-it-jobs-scraper.json) (import link: `https://scraperfinder.com/n8n/jobicy-remote-tech-and-it-jobs-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/jobicy-remote-tech-and-it-jobs-scraper/
- Actor: https://apify.com/nimbryxo-studio/jobicy-remote-tech-and-it-jobs-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/jobicy-remote-tech-and-it-jobs-scraper/

## Watch the Short

- [Track competing remote roles in one sheet](https://www.youtube.com/shorts/xrWHTI4sdVM)

## What it does

Remote tech and IT jobs from Jobicy's public feed, with keyword, region, industry, type, seniority, salary, company, and date filters; ID/URL lookup, batch status checks, and taxonomy export. Pages the full 7-day feed.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | What to collect: search the live feed, look up specific jobs, check whether stored jobs are still open, or export the filter taxonomies. |
| `query` | string | no |  | Text searched across Jobicy job content, for example 'python developer', 'react', or 'customer success'. Use 2-50 characters. Multiple words are matched together. |
| `geo` | string | no |  | Jobs open to this region or country. Use 'Anywhere' for roles open worldwide. |
| `industry` | string | no |  | Jobicy category, such as Software Engineering, Data Science & Analytics, or Marketing & Sales. |
| `jobTypes` | array | no | [] | Keep jobs matching any selected employment type. Leave empty for all types. |
| `levels` | array | no | [] | Keep jobs matching any selected seniority level. Leave empty for all levels. Jobs tagged 'Any' are only returned when no level is selected. |
| `companies` | array | no | [] | Keep only jobs from these companies (case-insensitive exact names). Leave empty for all companies. |
| `locationContains` | string | no |  | Extra text filter on the displayed location after fetching, for example 'USA' or 'Germany'. Leave empty for all locations. |
| `minSalary` | integer | no |  | Keep jobs whose effective salary upper bound is at least this number. Set salary currency and period for an exact comparison. |
| `maxSalary` | integer | no |  | Keep jobs whose effective salary lower bound is at most this number. Set salary currency and period for an exact comparison. |
| `salaryCurrency` | string | no |  | Only compare salaries in this currency. Leave empty to compare the source numbers as-is. |
| `salaryPeriod` | string | no |  | Only compare salaries with this pay period. Leave empty to compare the source numbers as-is. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "query": "python",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `title` | Title |
| `companyName` | Company Name |
| `sector` | Sector |
| `location` | Location |
| `jobTypes` | Job Types |
| `levels` | Levels |
| `salaryMin` | Salary Min |
| `salaryMax` | Salary Max |
| `salaryCurrency` | Salary Currency |
| `salaryPeriod` | Salary Period |
| `datePosted` | Date Posted |
| `jobUrl` | Job Url |

The full dataset has 7 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/jobicy-remote-tech-and-it-jobs-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
