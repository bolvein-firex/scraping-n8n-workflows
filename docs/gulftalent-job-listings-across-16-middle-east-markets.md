# GulfTalent Job Listings Across 16 Middle East Markets: free n8n workflow

A free n8n workflow that runs the [GulfTalent Job Listings Across 16 Middle East Markets](https://apify.com/vexaloom-labs/gulftalent-job-listings-across-16-middle-east) Apify Actor and returns `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` and more as clean, deduped rows for Google Sheets or your next node.

- Job: GulfTalent job listings across 16 middle east markets
- Platform: GulfTalent
- Workflow file: [workflows/gulftalent-job-listings-across-16-middle-east-markets.json](../workflows/gulftalent-job-listings-across-16-middle-east-markets.json) (import link: `https://scraperfinder.com/n8n/gulftalent-job-listings-across-16-middle-east-markets.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/gulftalent-job-listings-across-16-middle-east-markets/
- Actor: https://apify.com/vexaloom-labs/gulftalent-job-listings-across-16-middle-east
- Agent skill for the same Actor: https://scraperfinder.com/skills/gulftalent-job-listings-across-16-middle-east-markets/

## Watch the Short

- [UAE executive roles and salary in one sheet](https://www.youtube.com/shorts/QleqU-hmQcI)

## What it does

Search GulfTalent by keyword, category, industry, job type or nationality preference, or browse one employer's careers page, and get salary, description and preference details.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect: job search, one employer, pasted URLs, or salary benchmarks. |
| `searchQueries` | array | no | ["accountant"] | One or more job-title keywords. Each query is paginated in full and results are de-duplicated. Leave empty to browse all jobs that match the filters. |
| `country` | string | no | uae | Restrict jobs to one of GulfTalent's 38 markets. |
| `city` | string | no |  | Restrict jobs to a city. Selecting a city also selects its country. |
| `category` | string | no |  | Job function such as Accounting, Software or Logistics. |
| `industry` | string | no |  | The hiring company's industry sector. |
| `careerLevel` | string | no |  | Seniority required by the posting. |
| `employmentTypes` | array | no | [] | Any of: full-time, part-time, contract, temporary, internship. Leave empty for all types. |
| `nationality` | string | no |  | Only jobs aimed at this Gulf nationality. |
| `remoteOnly` | boolean | no | false | Keep only postings GulfTalent flags as remote. |
| `easyApplyOnly` | boolean | no | false | Keep only jobs that can be applied for on GulfTalent. |
| `exclusiveOnly` | boolean | no | false | Keep only GulfTalent-exclusive postings. |

12 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "fetchFullDetails": false,
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `title` | Title |
| `companyName` | Company Name |
| `country` | Country |
| `city` | City |
| `salaryMin` | Salary Min |
| `salaryMax` | Salary Max |
| `salaryCurrency` | Salary Currency |
| `median` | Median |
| `sampleSize` | Sample Size |
| `postedAt` | Posted At |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/gulftalent-job-listings-across-16-middle-east-markets.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
