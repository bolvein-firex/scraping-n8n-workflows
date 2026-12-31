# eJobs.ro Romania Job Search by City, Industry & Company: free n8n workflow

A free n8n workflow that runs the [eJobs.ro Romania Job Search by City, Industry & Company](https://apify.com/crawlyth-forge/ejobs-ro-romania-job-search-by-city-industry) Apify Actor and returns `title`, `companyName`, `location`, `contractTypes`, `postedDate` and more as clean, deduped rows for Google Sheets or your next node.

- Job: eJobs.ro romania job search
- Platform: eJobs.ro
- Workflow file: [workflows/ejobs-ro-romania-job-search-by-city-industry-and-company.json](../workflows/ejobs-ro-romania-job-search-by-city-industry-and-company.json) (import link: `https://scraperfinder.com/n8n/ejobs-ro-romania-job-search-by-city-industry-and-company.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/ejobs-ro-romania-job-search-by-city-industry-and-company/
- Actor: https://apify.com/crawlyth-forge/ejobs-ro-romania-job-search-by-city-industry
- Agent skill for the same Actor: https://scraperfinder.com/skills/ejobs-ro-romania-job-search-by-city-industry-and-company/

## What it does

Search eJobs.ro job listings by keyword, city/county, industry/department, or every open role at one employer, with contract type, career level, salary and posting dates per job.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch: free-text keyword search, browse by city/county, browse by industry/department, list a specific company's open jobs, or look up one or more jobs directly by URL. |
| `searchQuery` | string | no |  | Free-text keyword to search job titles for, e.g. `python`, `contabil`, `inginer constructii` (mode=search, required; optional refine in modes byLocation/byCategory; not used in… |
| `companyId` | integer | no |  | eJobs.ro's internal numeric company id (mode=byCompany, required). Every job record this actor returns already includes `companyId` and `companyUrl` — copy the id from a prior… |
| `companySlug` | string | no |  | Cosmetic URL slug from `companyUrl`, e.g. `profi-rom-food-srl` (mode=byCompany, optional). eJobs.ro resolves the company purely from `companyId`, so this can be left blank — any… |
| `jobUrls` | array | no | [] | One or more direct eJobs.ro job-detail URLs to look up, e.g. `https://www.ejobs.ro/user/locuri-de-munca//` — the same URL format this actor's own `url` output field returns… |
| `location` | string | no |  | Browse jobs in a specific major city, remotely, or abroad (mode=byLocation, required unless `county` is set; optional refine in other modes; not used in modes byCompany/byUrl). |
| `county` | string | no |  | Browse jobs across an entire Romanian county (mode=byLocation, required unless `location` is set; optional refine in other modes; not used in modes byCompany/byUrl). |
| `industry` | string | no |  | Browse jobs by employer industry (mode=byCategory, required unless `department` is set; optional refine in other modes; not used in modes byCompany/byUrl). |
| `department` | string | no |  | Browse jobs by job function / department (mode=byCategory, required unless `industry` is set; optional refine in other modes; not used in modes byCompany/byUrl). |
| `contractType` | string | no |  | Filter by employment contract type (modes search/byLocation/byCategory, optional; not used in modes byCompany/byUrl). |
| `careerLevel` | string | no |  | Filter by required seniority / experience level (modes search/byLocation/byCategory, optional; not used in modes byCompany/byUrl). |
| `educationLevel` | string | no |  | Filter by required education level (modes search/byLocation/byCategory, optional; not used in modes byCompany/byUrl). |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "manager",
  "companyId": 314533,
  "companySlug": "profi-rom-food-srl",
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
| `companyName` | Company Name |
| `location` | Location |
| `contractTypes` | Contract Types |
| `postedDate` | Posted Date |
| `url` | Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/ejobs-ro-romania-job-search-by-city-industry-and-company.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
