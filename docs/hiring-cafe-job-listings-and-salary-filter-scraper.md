# Hiring.cafe Job Listings & Salary Filter Scraper: free n8n workflow

A free n8n workflow that runs the [Hiring.cafe Job Listings & Salary Filter Scraper](https://apify.com/nimbryxo-studio/hiring-cafe-job-listings-and-salary-filter-scraper) Apify Actor and returns `title`, `companyName`, `seniorityLevel`, `salaryMin`, `salaryMax` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Hiring.cafe job listings scraper
- Platform: Hiring.cafe
- Workflow file: [workflows/hiring-cafe-job-listings-and-salary-filter-scraper.json](../workflows/hiring-cafe-job-listings-and-salary-filter-scraper.json) (import link: `https://scraperfinder.com/n8n/hiring-cafe-job-listings-and-salary-filter-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/hiring-cafe-job-listings-and-salary-filter-scraper/
- Actor: https://apify.com/nimbryxo-studio/hiring-cafe-job-listings-and-salary-filter-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/hiring-cafe-job-listings-and-salary-filter-scraper/

## Watch the Short

- [Filter job roles by salary and seniority](https://www.youtube.com/shorts/XzfG5AZIakk)

## What it does

Pull job postings aggregated by hiring.cafe and narrow them by salary range, seniority, workplace type, security clearance, required tech stack, and company.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `searchQueries` | array | no |  | Keywords to search on hiring.cafe (e.g., 'software engineer', 'data scientist'). Empty array or empty string returns unfiltered results. |
| `workplaceTypes` | array | no | ["Remote","Hybrid","Onsite"] | Filter by workplace type. Defaults to all three. |
| `locations` | array | no |  | Filter to jobs in these locations. Pass plain strings like ["San Francisco", "London", "United States"] OR objects with {label, value, countryCode, stateCode, city, lat, lng}. |
| `jobTitleQuery` | string | no |  | Filter to jobs whose TITLE contains this phrase. More precise than the general search query. |
| `jobDescriptionQuery` | string | no |  | Filter to jobs whose DESCRIPTION contains this phrase. |
| `technologyKeywordsQuery` | string | no |  | Match against the parsed tech-stack tags (e.g. python, react, kubernetes). |
| `requirementsKeywordsQuery` | string | no |  | Match against parsed requirement bullets. |
| `companyNames` | array | no |  | Only return jobs from these companies. Empty = all companies. |
| `excludedCompanyNames` | array | no |  | Exclude jobs from these companies. |
| `companyKeywords` | array | no |  | Substring match on company name. |
| `excludedCompanyKeywords` | array | no |  | Substring match on company name; exclude these. |
| `industries` | array | no |  | Filter to companies in these industries. |

14 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "software engineer"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `title` | Title |
| `companyName` | Company |
| `workplaceType` | Workplace |
| `seniorityLevel` | Seniority |
| `commitment` | Commitment |
| `salaryMin` | Min Salary |
| `salaryMax` | Max Salary |
| `applyUrl` | Apply |

The full dataset has 23 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `id` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/hiring-cafe-job-listings-and-salary-filter-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
