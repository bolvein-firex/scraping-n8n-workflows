# OnlineJobs.ph Filipino Remote Job Search & Salary Scraper: free n8n workflow

A free n8n workflow that runs the [OnlineJobs.ph Filipino Remote Job Search & Salary Scraper](https://apify.com/crawlyth-forge/online-jobs-ph-scraper) Apify Actor and returns `title`, `employerName`, `salaryText`, `salaryMonthlyMinPhp`, `salaryMonthlyMaxPhp` and more as clean, deduped rows for Google Sheets or your next node.

- Job: OnlineJobs.ph filipino remote job search scraper
- Platform: OnlineJobs.ph
- Workflow file: [workflows/onlinejobs-ph-filipino-remote-job-search-and-salary-scraper.json](../workflows/onlinejobs-ph-filipino-remote-job-search-and-salary-scraper.json) (import link: `https://scraperfinder.com/n8n/onlinejobs-ph-filipino-remote-job-search-and-salary-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/onlinejobs-ph-filipino-remote-job-search-and-salary-scraper/
- Actor: https://apify.com/crawlyth-forge/online-jobs-ph-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/onlinejobs-ph-filipino-remote-job-search-and-salary-scraper/

## What it does

Scrape OnlineJobs.ph remote Filipino jobs by keyword, category, skill, pay or date. Get full descriptions, parsed salary, hours, employer details and application links, with pagination and new-job monitoring.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Choose a keyword search, fetch saved search/category URLs, or look up individual job IDs. |
| `searchQuery` | string | no | python | Mode=search. Keyword matched against job titles and descriptions. Leave empty to browse all jobs (optionally inside a category). |
| `searchUrls` | array | no | [] | Mode=url. OnlineJobs.ph job search or category URLs, e.g. `https://www.onlinejobs.ph/jobseekers/jobsearch?jobkeyword=seo` or `https://www.onlinejobs.ph/jobseekers/search/c/software.` |
| `jobIds` | array | no | [] | Mode=detail. Numeric job IDs or full job URLs, e.g. 1772726 or `https://www.onlinejobs.ph/jobseekers/job/web-developer-1772726.` |
| `category` | string | no | all | Mode=search. Restrict the keyword search to one OnlineJobs.ph top-level category. Use All categories for no restriction. |
| `employmentTypes` | array | no | [] | Only keep jobs with these work types. Leave empty for every type. Jobs without a stated type are kept. |
| `skills` | array | no | [] | Only keep jobs requiring all of these skills. Accepts skill names, IDs or paths, e.g. Wordpress, 583, or Software > .Net. Matching uses OnlineJobs.ph skill tags. |
| `excludeKeywords` | array | no | [] | Drop jobs whose title or description contains any of these words. Useful for filtering out roles you never want. |
| `postedWithinDays` | string | no | any | Only keep jobs posted within this many days. Jobs without a posting timestamp are kept. |
| `salaryMinMonthlyPhp` | integer | no |  | Only keep jobs whose parsed PHP pay reaches this monthly amount. Hourly, daily, weekly and yearly PHP pay is converted (160 hours, 22 days, 52/12 weeks per month). |
| `salaryMaxMonthlyPhp` | integer | no |  | Only keep jobs whose parsed PHP pay starts at or below this monthly amount. Uses the same conversion as the minimum. |
| `fetchDetails` | boolean | no | true | Open each job page for the full description, hours per week, updated date, exact work type and required skills. Turn off for a faster list-only run. |

4 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "maxPages": 1,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.5:

| Field | Label |
|---|---|
| `title` | Title |
| `employerName` | Employer Name |
| `employmentType` | Employment Type |
| `salaryText` | Salary Text |
| `salaryMonthlyMinPhp` | Salary Monthly Min Php |
| `salaryMonthlyMaxPhp` | Salary Monthly Max Php |
| `hoursPerWeek` | Hours Per Week |
| `postedDate` | Posted Date |
| `skills` | Skills |
| `jobUrl` | Job Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/onlinejobs-ph-filipino-remote-job-search-and-salary-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
