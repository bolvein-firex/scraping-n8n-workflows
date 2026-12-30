# Levels.fyi Tech Pay & H-1B Salary Data Scraper: free n8n workflow

A free n8n workflow that runs the [Levels.fyi Tech Pay & H-1B Salary Data Scraper](https://apify.com/crawlyth-forge/levels-fyi-pay-leveling-and-leaderboard-scraper) Apify Actor and returns `source`, `company`, `jobFamily`, `level`, `baseSalary` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Levels.fyi tech pay scraper
- Platform: Levels.fyi
- Workflow file: [workflows/levels-fyi-tech-pay-and-h-1b-salary-data-scraper.json](../workflows/levels-fyi-tech-pay-and-h-1b-salary-data-scraper.json) (import link: `https://scraperfinder.com/n8n/levels-fyi-tech-pay-and-h-1b-salary-data-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/levels-fyi-tech-pay-and-h-1b-salary-data-scraper/
- Actor: https://apify.com/crawlyth-forge/levels-fyi-pay-leveling-and-leaderboard-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/levels-fyi-tech-pay-and-h-1b-salary-data-scraper/

## What it does

Pull Levels.fyi pay by company, role and level with base, stock, bonus and total compensation, plus H-1B LCA filings with wages, prevailing wages, worksites and job titles by employer for tech salary benchmarking.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | byCompanyByRole | What to scrape. Levels.fyi modes cover company/role compensation, leaderboards, search and URL routing; the h1b* modes use the Levels.fyi H-1B salary database… |
| `source` | string | no | auto | Which data source to use. `auto` routes from the chosen mode and legacy inputs: Levels.fyi compensation by default, DOL LCA for `search`/`byCaseNumbers` with LCA fields, and the… |
| `company` | string | no | google | Levels.fyi company slug or name (modes=byCompany / byCompanyByRole / byCompanyByRoleLevel). For H-1B and USCIS employer searches use `employerName`. |
| `role` | string | no | software-engineer | Job-family slug (modes=byCompanyByRole / byCompanyByRoleLevel / byRole / byRoleLocation). All 176 live Levels.fyi job-family slugs are listed. |
| `h1bYear` | string | no | latest | Which Levels.fyi H-1B filing year to scan (modes=h1bSalarySearch with source=levelsH1b). `latest` is the newest published year; `all` scans across all years (first 500 pages). |
| `fiscalYear` | string | no | latest | Which DOL LCA disclosure file to scan (source=dolLca). `latest` auto-discovers the newest quarterly file; older years are closed/final cumulative Q4 files. |
| `uscisFiscalYear` | string | no | latest | Which USCIS H-1B Employer Data Hub file to scan (source=uscisH1b). The public archive covers FY2009-FY2023; `latest` is the newest archived year (FY2023). |
| `caseNumbers` | array | no | [] | Exact LCA case numbers to look up, e.g. `I-200-25181-143022`. |
| `employerName` | string | no |  | Case-insensitive substring match on employer legal name or trade name/DBA for DOL LCA, employer name for Levels.fyi H-1B and USCIS, and employment ranking filters. |
| `jobTitle` | string | no |  | Case-insensitive substring match on the job title (DOL LCA, Levels.fyi H-1B, BLS OEWS). For a full SOC occupation-title filter use `socTitle`. |
| `socCode` | string | no |  | Exact match or prefix match against the Standard Occupational Classification code, e.g. `19-2031` or `19-2031.00`. |
| `caseStatus` | string | no |  | Filter to a specific case status. |

47 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "includeSamples": false,
  "includeRedactedSamples": false,
  "maxItems": 10,
  "mode": "byCompanyByRole",
  "search": "New York, NY",
  "maxTotalCompensation": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxTotalCompensation` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `company` | Company |
| `jobFamily` | Job Family |
| `level` | Level |
| `jobTitle` | Job Title |
| `baseSalary` | Base Salary |
| `totalCompensation` | Total Compensation |
| `medianTotalCompensation` | Median Total Compensation |
| `worksiteCity` | Worksite City |
| `worksiteState` | Worksite State |
| `filingYear` | Filing Year |
| `url` | Url |

The full dataset has 11 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/levels-fyi-tech-pay-and-h-1b-salary-data-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
