# Handshake Campus Jobs & Employer Showcase Extractor: free n8n workflow

A free n8n workflow that runs the [Handshake Campus Jobs & Employer Showcase Extractor](https://apify.com/dataspryva/handshake-campus-jobs-and-employer-showcase) Apify Actor and returns `title`, `company`, `location`, `salary`, `postedDate` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Handshake campus jobs scraper
- Platform: Handshake
- Workflow file: [workflows/handshake-campus-jobs-and-employer-showcase-extractor.json](../workflows/handshake-campus-jobs-and-employer-showcase-extractor.json) (import link: `https://scraperfinder.com/n8n/handshake-campus-jobs-and-employer-showcase-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/handshake-campus-jobs-and-employer-showcase-extractor/
- Actor: https://apify.com/dataspryva/handshake-campus-jobs-and-employer-showcase
- Agent skill for the same Actor: https://scraperfinder.com/skills/handshake-campus-jobs-and-employer-showcase-extractor/

## Watch the Short

- [Build a campus salary sheet you can trust](https://www.youtube.com/shorts/P8pIw6mEL2I)

## What it does

Scrape public Handshake jobs by keyword, role, city or URL, plus 40,000+ employer profiles with industry, size, website and reviews. Structured pay, locations, dates and full descriptions. No login.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchJobs | What to scrape. |
| `searchQuery` | string | no |  | Words matched against job titles and descriptions (mode=searchJobs/bySearchUrls). Leave empty to browse. |
| `jobRole` | string | no | any | Handshake role category used for discovery (mode=searchJobs/bySearchUrls). |
| `internshipRole` | string | no | any | Internship role category from the public /internships/ pages (implies internshipsOnly; mode=searchJobs). |
| `location` | string | no | any | City with a published Handshake jobs page (mode=searchJobs/bySearchUrls). |
| `workplace` | string | no | any | Remote, hybrid or on-site filter. |
| `employmentType` | string | no | any | Full-time or part-time filter. |
| `internshipsOnly` | boolean | no | false | Keep jobs whose title or description mentions an internship or co-op. |
| `postedWithinDays` | integer | no |  | Keep jobs posted in the last N days (1-365). Leave empty for any date. |
| `companyFilter` | string | no |  | Keep jobs whose employer name contains this text. |
| `minSalary` | integer | no |  | Keep jobs whose published maximum pay is at least this amount. Compare with the pay period selected below. |
| `salaryPeriod` | string | no | any | Restrict to jobs with pay published per year, month or hour. |

12 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "jobRole": "software-engineering",
  "includeDescriptions": false,
  "maxItems": 25,
  "maxEmployers": 1,
  "maxReviewsPerEmployer": 1,
  "mode": "searchJobs",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `title` | Title |
| `company` | Company |
| `location` | Location |
| `employmentType` | Employment Type |
| `salary` | Salary |
| `postedDate` | Posted Date |
| `jobUrl` | Job Url |

The full dataset has 6 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/handshake-campus-jobs-and-employer-showcase-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
