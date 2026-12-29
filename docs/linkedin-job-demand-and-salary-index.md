# LinkedIn Job Demand & Salary Index: free n8n workflow

A free n8n workflow that runs the [LinkedIn Job Demand & Salary Index](https://apify.com/crawlyth-forge/linkedin-job-demand-salary-index) Apify Actor and returns `keyword`, `location`, `companyName`, `openRoles`, `hiringVelocityScore` and more as clean, deduped rows for Google Sheets or your next node.

- Job: LinkedIn job demand
- Platform: LinkedIn
- Workflow file: [workflows/linkedin-job-demand-and-salary-index.json](../workflows/linkedin-job-demand-and-salary-index.json) (import link: `https://scraperfinder.com/n8n/linkedin-job-demand-and-salary-index.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/linkedin-job-demand-and-salary-index/
- Actor: https://apify.com/crawlyth-forge/linkedin-job-demand-salary-index
- Agent skill for the same Actor: https://scraperfinder.com/skills/linkedin-job-demand-and-salary-index/

## What it does

Turn public LinkedIn job search into labour-market metrics per keyword and location: open-role counts, 24-hour and weekly new postings, hiring-company concentration, seniority mix and disclosed pay percentiles. No login.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | marketIndex | marketIndex builds one row per keyword x location cell; companyBenchmark builds one row per company with sample diffing against the previous run. |
| `keywords` | array | no | [] | (mode=marketIndex) Role or skill keywords, one search per keyword x location. Example: "data engineer". |
| `locations` | array | no | [] | (mode=marketIndex) Countries, regions or cities in any language or a LinkedIn geoId (e.g. "Germany", "New York, NY", "geoId:103644278"). |
| `companies` | array | no | [] | (mode=companyBenchmark) Company names, LinkedIn company URLs/slugs, or numeric company IDs. Example: "Amazon" or "`https://www.linkedin.com/company/microsoft".` |
| `timePosted` | string | no | any | (mode=marketIndex) Base open-role count window. Company benchmarks always count all open roles and report 24-hour and 7-day counts separately. |
| `easyApply` | boolean | no | false | Restrict counts and samples to postings accepting Easy Apply. |
| `under10Applicants` | boolean | no | false | Restrict counts and samples to postings with fewer than 10 applicants at query time. |
| `companyIds` | array | no | [] | (mode=marketIndex) Optional numeric LinkedIn company IDs; every cell is then restricted to those employers. |
| `maxCells` | integer | no | 50 | Hard cap on output rows (keyword x location cells, or companies). |
| `maxSampledJobsPerCell` | integer | no | 60 | How many search-result cards to collect per cell, from 10 to 200. They feed the company, location, workplace and posting-age shares. |
| `maxJobDetailsPerCell` | integer | no | 20 | How many sampled postings to open for seniority, employment type, industry and disclosed salary. 0 disables detail enrichment. |
| `topCompaniesCount` | integer | no | 10 | How many hiring companies to list per market cell. |

1 more optional field on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "keywords": [
    "data engineer"
  ],
  "locations": [
    "Germany"
  ],
  "companies": [
    "Amazon"
  ],
  "maxCells": 1,
  "maxSampledJobsPerCell": 20,
  "maxJobDetailsPerCell": 5,
  "topCompaniesCount": 5,
  "mode": "marketIndex"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxSampledJobsPerCell` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.6:

| Field | Label |
|---|---|
| `keyword` | Keyword |
| `location` | Location |
| `companyName` | Company |
| `openRoles` | Open roles |
| `newRoles24h` | New 24h |
| `newRoles7d` | New 7d |
| `hiringVelocityScore` | Velocity |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/linkedin-job-demand-and-salary-index.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
