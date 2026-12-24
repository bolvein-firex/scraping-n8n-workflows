# RemoteOK Job Board Tag & Region Filter Tool: free n8n workflow

A free n8n workflow that runs the [RemoteOK Job Board Tag & Region Filter Tool](https://apify.com/dataspryva/remoteok-job-board-tag-and-region-filter-tool) Apify Actor and returns `company`, `location`, `salaryMin`, `salaryMax`, `tags` and more as clean, deduped rows for Google Sheets or your next node.

- Job: RemoteOK job board tag
- Platform: RemoteOK
- Workflow file: [workflows/remoteok-job-board-tag-and-region-filter-tool.json](../workflows/remoteok-job-board-tag-and-region-filter-tool.json) (import link: `https://scraperfinder.com/n8n/remoteok-job-board-tag-and-region-filter-tool.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/remoteok-job-board-tag-and-region-filter-tool/
- Actor: https://apify.com/dataspryva/remoteok-job-board-tag-and-region-filter-tool
- Agent skill for the same Actor: https://scraperfinder.com/skills/remoteok-job-board-tag-and-region-filter-tool/

## Watch the Short

- [Your remote hiring sheet, ready to filter](https://www.youtube.com/shorts/f_fiQonRv2U)

## What it does

Search RemoteOK's remote job board by keyword, tag, region, or salary range, or fetch jobs by direct URL, and get position, company, salary, tags, location, and apply link for each listing.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `searchQuery` | string | no | engineer | Free-text query matched against job title, company name, description, and tags (mode=search). Case-insensitive substring match. |
| `tag` | string | no | python | Single Remote OK tag. Use lowercase, hyphen-separated values (e.g. `python`, `rust`, `nextjs`, `typescript`, `vue3`, `gatsby`, `terraform`, `data-science`, `customer-support`). |
| `tags` | array | no | [] | List of Remote OK tags. The actor fetches each tag separately and merges results (jobs matching ANY of the tags). |
| `startUrls` | array | no | [] | Direct Remote OK job URLs, e.g. `https://remoteok.com/remote-jobs/remote-senior-backend-engineer-acme-12345`. |
| `region` | string | no | any | Filter jobs by region. Remote OK encodes worldwide jobs with a `digital nomad` tag and otherwise hints region via the `location` field. `any` returns all jobs. |
| `minSalary` | integer | no |  | Drop jobs whose published max salary is below this value. Jobs without a published salary are dropped only when this filter is set. |
| `maxSalary` | integer | no |  | Drop jobs whose published min salary is above this value. |
| `postedSinceDays` | integer | no |  | Only emit jobs posted within the last N days. Leave blank for no time filter. |
| `salaryOnly` | boolean | no | false | Drop jobs that do not publish a salary range. |
| `containsKeyword` | string | no |  | Extra substring filter applied to the job title, company name, and description (case-insensitive). |
| `enrichDetails` | boolean | no | false | Fetch each emitted job's page once to add the salary range, applicant location restrictions, valid-through date, employment type, industry, benefits, and work hours. |

1 more optional field on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 50, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `company` | Company |
| `location` | Location |
| `salaryMin` | Salary Min |
| `salaryMax` | Salary Max |
| `tags` | Tags |
| `postedAt` | Posted At |
| `url` | Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/remoteok-job-board-tag-and-region-filter-tool.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
