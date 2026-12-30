# SAM.gov Federal Contract & Award Notice Scraper: free n8n workflow

A free n8n workflow that runs the [SAM.gov Federal Contract & Award Notice Scraper](https://apify.com/crawlyth-forge/sam-gov-federal-contract-and-award-notice-scraper) Apify Actor and returns `title`, `department`, `agency`, `postedDate`, `responseDeadline` and more as clean, deduped rows for Google Sheets or your next node.

- Job: SAM.gov federal contract scraper
- Platform: SAM.gov
- Workflow file: [workflows/sam-gov-federal-contract-and-award-notice-scraper.json](../workflows/sam-gov-federal-contract-and-award-notice-scraper.json) (import link: `https://scraperfinder.com/n8n/sam-gov-federal-contract-and-award-notice-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/sam-gov-federal-contract-and-award-notice-scraper/
- Actor: https://apify.com/crawlyth-forge/sam-gov-federal-contract-and-award-notice-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/sam-gov-federal-contract-and-award-notice-scraper/

## What it does

Search US federal contract opportunities and award notices on SAM.gov by keyword, NAICS/PSC code, set-aside, state, agency, award number and date range, or fetch specific notices by ID or URL. No API key, account or cookie required; returns full details, contacts and attachment links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `operation` | string | no | search | Search notices with filters, or fetch specific notices by ID or sam.gov URL. |
| `mode` | string | no |  | Legacy mode value accepted for backward compatibility. Use `operation` instead. |
| `searchQuery` | string | no |  | Words to match in notice titles and descriptions. Leave empty to browse by filters only. |
| `matchMode` | string | no | ALL | How multiple keywords must match. Best match sorting uses relevance when keywords are set. |
| `noticeType` | string | no |  | Restrict results to one notice type, such as solicitations or award notices. |
| `naicsCode` | string | no |  | One or more NAICS codes, comma-separated. Ranges are accepted, e.g. 541511,541512 or 561730-561740. |
| `pscCode` | string | no |  | One or more PSC codes, comma-separated, e.g. D302 or 7A21. |
| `setAside` | string | no |  | Small-business and socioeconomic set-aside designation. |
| `organizationId` | string | no |  | Optional SAM.gov federal organization ID, or a comma-separated list, to restrict results to specific departments, agencies or offices. |
| `placeOfPerformanceState` | string | no |  | US state or territory where the work will be performed. |
| `placeOfPerformanceCountry` | string | no |  | Three-letter country code, e.g. USA. Leave empty for all countries. |
| `postedFrom` | string | no |  | Only notices published on or after this date (YYYY-MM-DD). |

13 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "software",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `noticeId` | Notice Id |
| `title` | Title |
| `department` | Department |
| `agency` | Agency |
| `postedDate` | Posted Date |
| `responseDeadline` | Response Deadline |
| `naicsCode` | Naics Code |
| `setAside` | Set Aside |
| `awardAmount` | Award Amount |
| `awardeeName` | Awardee Name |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/sam-gov-federal-contract-and-award-notice-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
