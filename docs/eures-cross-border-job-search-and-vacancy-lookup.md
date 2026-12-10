# EURES Cross-Border Job Search & Vacancy Lookup: free n8n workflow

A free n8n workflow that runs the [EURES Cross-Border Job Search & Vacancy Lookup](https://apify.com/vexaloom-labs/eures-cross-border-job-search-and-vacancy-lookup) Apify Actor and returns `title`, `employerName`, `countries`, `positionScheduleCodes`, `positionOfferingCode` and more as clean, deduped rows for Google Sheets or your next node.

- Job: EURES Cross-Border job search
- Platform: EURES
- Workflow file: [workflows/eures-cross-border-job-search-and-vacancy-lookup.json](../workflows/eures-cross-border-job-search-and-vacancy-lookup.json) (import link: `https://scraperfinder.com/n8n/eures-cross-border-job-search-and-vacancy-lookup.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/eures-cross-border-job-search-and-vacancy-lookup/
- Actor: https://apify.com/vexaloom-labs/eures-cross-border-job-search-and-vacancy-lookup
- Agent skill for the same Actor: https://scraperfinder.com/skills/eures-cross-border-job-search-and-vacancy-lookup/

## Watch the Short

- [Cross-border vacancies, ready for your hiring sheet](https://www.youtube.com/shorts/s-50u5Ehi1A)

## What it does

Search EURES's cross-border EEA job vacancy index by keyword, country, region, sector, contract type, education level and more, or fetch full detail - salary, benefits, contacts - for specific vacancy IDs.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `searchQuery` | string | no | developer | Free-text keyword to search for (mode=search). Matches job title, description and employer name depending on `searchIn`. |
| `searchIn` | string | no | EVERYWHERE | Where the search query is matched. |
| `jobIds` | array | no | [] | EURES job vacancy IDs or full detail-page URLs, as found in the `jobId` or `sourceUrl` output field, e.g. |
| `countries` | array | no | [] | Restrict results to job locations in these countries. Leave empty for all EEA countries. |
| `regionCodes` | array | no | [] | Restrict results to job locations in these region codes (finer-grained than `countries`), e.g. `deb` for Berlin (Germany) or `no0b` for Trondelag (Norway). |
| `sectors` | array | no | [] | Restrict results to these NACE Rev.2 business sectors. |
| `positionOfferingCodes` | array | no | [] | Restrict results to these contract/position offering types. |
| `positionScheduleCodes` | array | no | [] | Restrict results to these work schedules. |
| `educationLevels` | array | no | [] | Restrict results to these required education levels. |
| `experienceLevels` | array | no | [] | Restrict results to these required-experience bands. |
| `languageSkills` | array | no | [] | Restrict results to jobs requiring at least basic proficiency in these languages. |

9 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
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
| `employerName` | Employer Name |
| `countries` | Countries |
| `positionScheduleCodes` | Position Schedule Codes |
| `positionOfferingCode` | Position Offering Code |
| `publicationDate` | Publication Date |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/eures-cross-border-job-search-and-vacancy-lookup.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
