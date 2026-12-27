# Greenhouse & ATS Job Board Scraper: Open Roles by Company: free n8n workflow

A free n8n workflow that runs the [Greenhouse & ATS Job Board Scraper: Open Roles by Company](https://apify.com/dataspryva/greenhouse-ats-job-board-lookup-by-company) Apify Actor and returns `source`, `title`, `companySlug`, `companyName`, `location` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Greenhouse & ATS job board scraper
- Platform: Greenhouse
- Workflow file: [workflows/greenhouse-ats-job-board-lookup-by-company.json](../workflows/greenhouse-ats-job-board-lookup-by-company.json) (import link: `https://scraperfinder.com/n8n/greenhouse-ats-job-board-lookup-by-company.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/greenhouse-ats-job-board-lookup-by-company/
- Actor: https://apify.com/dataspryva/greenhouse-ats-job-board-lookup-by-company
- Agent skill for the same Actor: https://scraperfinder.com/skills/greenhouse-ats-job-board-lookup-by-company/

## What it does

Scrape roles from Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Recruitee, Personio, Teamtailor, BambooHR, Breezy HR, Pinpoint and Rippling by slug, URL, name or domain. Get pay, locations, departments, dates, descriptions and apply links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | companyJobs | What to fetch: jobs from company boards, specific job URLs, or company board lookup. |
| `source` | string | no | auto | Which applicant-tracking platform the companies use. Auto detects the platform from pasted board or job URLs and uses Greenhouse for bare tokens, names and domains. |
| `companies` | array | no |  | Board tokens, board URLs, job URLs, company names or domains. Examples: "stripe", "instawork", "`https://job-boards.greenhouse.io/figma",` "`https://jobs.lever.co/wealthfront"…` |
| `jobUrls` | array | no |  | Full job-page URLs to fetch one by one across Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Recruitee, Personio, Teamtailor, BambooHR, Breezy HR or Pinpoint. |
| `searchQuery` | string | no |  | Keyword filter for job modes (title, company, location, department, office and description when content is on) or company directory text in mode=companySearch. |
| `titleKeywords` | array | no |  | Keep jobs whose title contains any of these words (case-insensitive). |
| `excludeTitleKeywords` | array | no |  | Drop jobs whose title contains any of these words (case-insensitive). |
| `locations` | array | no |  | Keep jobs whose location or office contains any of these words, e.g. Remote, London, New York. |
| `departments` | array | no |  | Keep jobs in departments that contain any of these words, e.g. Engineering, Sales. |
| `offices` | array | no |  | Keep jobs in offices that contain any of these words, e.g. London, New York, Remote. |
| `workplaceType` | string | no | any | Keep remote, hybrid or on-site roles. Jobs without a stated arrangement are dropped when this is not Any. |
| `employmentType` | string | no | any | Keep full-time, part-time, contract, internship, temporary, volunteer or other roles when the employer states it. |

12 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "companies": [
    "airbnb"
  ],
  "maxItems": 25,
  "mode": "companyJobs",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Title |
| `companySlug` | Company Slug |
| `companyName` | Company Name |
| `location` | Location |
| `departments` | Departments |
| `employmentType` | Employment Type |
| `workplaceType` | Workplace Type |
| `publishedAt` | Published At |
| `updatedAt` | Updated At |
| `applyUrl` | Apply Url |
| `region` | Region |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/greenhouse-ats-job-board-lookup-by-company.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
