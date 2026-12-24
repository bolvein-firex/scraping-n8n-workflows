# Seek.com.au Job Search with Salary & Work-Type Filters: free n8n workflow

A free n8n workflow that runs the [Seek.com.au Job Search with Salary & Work-Type Filters](https://apify.com/nimbryxo-studio/seek-com-au-job-search-with-salary-and-work-type) Apify Actor and returns `shareLink`, `title`, `companyLogo`, `salary`, `salaryDetails` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Seek.com.au job search
- Platform: Seek.com.au
- Workflow file: [workflows/seek-com-au-job-search-with-salary-and-work-type-filters.json](../workflows/seek-com-au-job-search-with-salary-and-work-type-filters.json) (import link: `https://scraperfinder.com/n8n/seek-com-au-job-search-with-salary-and-work-type-filters.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/seek-com-au-job-search-with-salary-and-work-type-filters/
- Actor: https://apify.com/nimbryxo-studio/seek-com-au-job-search-with-salary-and-work-type
- Agent skill for the same Actor: https://scraperfinder.com/skills/seek-com-au-job-search-with-salary-and-work-type-filters/

## Watch the Short

- [Your salary sheet starts with public job ads](https://www.youtube.com/shorts/RnAktOn7kOE)

## What it does

Search SEEK Australia and New Zealand by keyword, location, work type, salary, date or classification, or paste search/company/job URLs. Returns full descriptions, parsed salary, contacts, company profiles and applicant counts from SEEK's JSON API.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `searchUrls` | array | no | [] | Paste SEEK search URLs, category pages, company pages or direct job links. AU and NZ links can be mixed. Leave empty to search by keywords/filters below. |
| `searchTerms` | array | no | [] | One search per keyword phrase, e.g. "python developer", "registered nurse". Results from all phrases are merged and de-duplicated. |
| `location` | string | no |  | City, suburb or region, e.g. "Sydney", "Geelong", "Auckland". Use with the state and radius below to narrow a keyword search. |
| `state` | string | no |  | Australian state or territory. State abbreviations from old tasks are mapped automatically. For VIC and WA, SEEK resolves a state-only search to Melbourne/Perth; add a regional… |
| `postCode` | string | no |  | Australian 4-digit postcode. Used as the search location when no city is supplied. |
| `radius` | integer | no |  | Radius around the location or postcode. Requires Location or Postcode to have an effect. |
| `country` | string | no | AU | Australia (seek.com.au) or New Zealand (seek.co.nz). NZ keyword searches use SEEK's New Zealand market automatically. |
| `workTypes` | array | no | [] | Keep only these employment types. Applied on SEEK's side, so pages fill with matching jobs. |
| `workArrangements` | array | no | [] | Keep only on-site, hybrid or remote jobs. |
| `dateRange` | string | no | any | Only jobs posted within this window. SEEK's own date filter, re-checked per record. |
| `salaryType` | string | no | any | Annual or hourly. Old values (AnnualPackage, YearlyPackage, HourlyRate, MonthlyPackage) are mapped automatically. When set, jobs without a parsed salary of that basis are skipped. |
| `salaryMin` | integer | no |  | Minimum salary in the market's currency. SEEK's salary filter plus a local check on the parsed salary label. |

14 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchUrls": [
    "https://au.seek.com/software-engineer-jobs/in-All-Melbourne-VIC"
  ],
  "maxItems": 25,
  "scrapeJobDetails": false,
  "maxConcurrency": 2,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's README (Output section), build 2.0.1:

| Field | Label |
|---|---|
| `id` | Id |
| `shareLink` | Share Link |
| `title` | Title |
| `companyLogo` | Company Logo |
| `location` | Location |
| `workTypeLabels` | Work Type Labels |
| `salary` | Salary |
| `salaryDetails` | Salary Details |
| `classifications` | Classifications |
| `contactMatches` | Contact Matches |
| `branding` | Branding |
| `companyProfile` | Company Profile |
| `tags` | Tags |
| `market` | Market |
| `detailFetched` | Detail Fetched |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `id` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/seek-com-au-job-search-with-salary-and-work-type-filters.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
