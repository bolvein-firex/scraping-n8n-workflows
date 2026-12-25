# USAJOBS Federal Vacancy & Pay Grade Finder: free n8n workflow

A free n8n workflow that runs the [USAJOBS Federal Vacancy & Pay Grade Finder](https://apify.com/dataspryva/usajobs-federal-vacancy-and-pay-grade-finder) Apify Actor and returns `positionTitle`, `organizationName`, `payScale`, `salaryMin`, `salaryMax` and more as clean, deduped rows for Google Sheets or your next node.

- Job: USAJOBS federal vacancy
- Platform: USAJOBS
- Workflow file: [workflows/usajobs-federal-vacancy-and-pay-grade-finder.json](../workflows/usajobs-federal-vacancy-and-pay-grade-finder.json) (import link: `https://scraperfinder.com/n8n/usajobs-federal-vacancy-and-pay-grade-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/usajobs-federal-vacancy-and-pay-grade-finder/
- Actor: https://apify.com/dataspryva/usajobs-federal-vacancy-and-pay-grade-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/usajobs-federal-vacancy-and-pay-grade-finder/

## Watch the Short

- [Federal AI jobs and pay in one sheet](https://www.youtube.com/shorts/Rv496geYbdg)

## What it does

Search live USAJOBS federal postings by keyword, location, agency, GS pay grade, schedule, clearance and hiring path. Returns salary range, duties, qualifications, remote/telework status and application deadlines without an API key.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchJobs | Search federal vacancies, or read full details for job links you already have. |
| `keyword` | string | no |  | Job title, skill or keyword to search for (for example "software engineer" or "data analyst"). |
| `locationName` | string | no |  | City, state or country to search in, for example "Washington, DC" or "Germany". |
| `department` | string | no |  | Parent federal department name, acronym or code, for example "Department of Defense", "DOD" or "DD". Comma-separate several values. |
| `agency` | string | no |  | Agency or department name, acronym or code, for example "NASA", "Department of the Navy" or "NV27". Comma-separate several values. |
| `jobCategoryCode` | string | no |  | Four-digit federal occupational series codes, comma-separated (for example "2210" for IT or "0343" for management analysis). |
| `gradeMin` | integer | no |  | Lowest GS-equivalent grade to include (1-15). |
| `gradeMax` | integer | no |  | Highest GS-equivalent grade to include (1-15). |
| `schedule` | string | no |  | Filter by the posting's work schedule. |
| `hiringPath` | string | no |  | Filter by the audience the posting is open to. |
| `securityClearance` | string | no |  | Filter by the clearance level a posting requires. |
| `jobType` | string | no |  | Filter by appointment or job type. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "keyword": "software engineer",
  "includeDetails": false,
  "maxItems": 25,
  "mode": "searchJobs"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `positionTitle` | Position Title |
| `organizationName` | Organization Name |
| `payScale` | Pay Scale |
| `payGradeMin` | Pay Grade Min |
| `payGradeMax` | Pay Grade Max |
| `locationName` | Location Name |
| `salaryMin` | Salary Min |
| `salaryMax` | Salary Max |
| `applicationCloseDate` | Application Close Date |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/usajobs-federal-vacancy-and-pay-grade-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
