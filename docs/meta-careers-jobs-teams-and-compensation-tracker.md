# Meta Careers Jobs, Teams & Compensation Tracker: free n8n workflow

A free n8n workflow that runs the [Meta Careers Jobs, Teams & Compensation Tracker](https://apify.com/crawlyth-forge/meta-careers-scraper) Apify Actor and returns `title`, `teams`, `locationNames`, `datePosted`, `compensationMinimum` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Meta careers jobs, teams
- Platform: Meta
- Workflow file: [workflows/meta-careers-jobs-teams-and-compensation-tracker.json](../workflows/meta-careers-jobs-teams-and-compensation-tracker.json) (import link: `https://scraperfinder.com/n8n/meta-careers-jobs-teams-and-compensation-tracker.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/meta-careers-jobs-teams-and-compensation-tracker/
- Actor: https://apify.com/crawlyth-forge/meta-careers-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/meta-careers-jobs-teams-and-compensation-tracker/

## Watch the Short

- [Track Meta AI roles without checking every tab](https://www.youtube.com/shorts/0DqDf3-CNFM)

## What it does

Search Meta's careers portal by keyword, team, sub-team, technology, office, employment type or remote status. Get full job descriptions, qualifications, locations, posted dates, compensation ranges and new/closed job change tracking without cookies.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. Search scans Meta's careers portal with filters, Job details looks up specific job IDs or URLs, and Change tracking compares the current result set with the… |
| `searchQuery` | string | no |  | Keyword searched across job titles and descriptions, for example `software engineer`, `data scientist` or `product manager` (mode=search or changes). |
| `teams` | array | no | [] | Keep jobs from one or more Meta teams. Empty means every team (mode=search or changes). |
| `subTeams` | array | no | [] | Keep jobs from one or more sub-teams. Empty means every sub-team (mode=search or changes). |
| `technologies` | array | no | [] | Keep jobs attached to one or more Meta products or technologies. Empty means all products (mode=search or changes). |
| `locations` | array | no | [] | Keep jobs in one or more Meta offices. Remote entries are listed explicitly; empty means every office (mode=search or changes). |
| `employmentTypes` | array | no | [] | Keep full-time, internship or short-term roles. Empty means every employment type (mode=search or changes). |
| `remoteOnly` | boolean | no | false | Keep only jobs that can be done remotely somewhere (mode=search or changes). |
| `sortBy` | string | no | relevance | Order of the job list. Relevance follows Meta's default ranking; Newest puts the most recently posted jobs first. |
| `jobIdsOrUrls` | array | no | [] | Meta job IDs or job detail URLs, for example `1510642494269521` or `https://www.metacareers.com/profile/job_details/1510642494269521/` (mode=jobDetails). |
| `includeDetails` | boolean | no | true | Open each job's detail page for the full description, responsibilities, qualifications, posted date, employment type, reference code and compensation. |
| `offset` | integer | no | 0 | Skip this many matching jobs before emitting rows. Use with Max items to page through a large result set (mode=search). |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "maxConcurrency": 2,
  "mode": "search",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `title` | Title |
| `teams` | Teams |
| `locationNames` | Location Names |
| `employmentType` | Employment Type |
| `datePosted` | Date Posted |
| `compensationMinimum` | Compensation Minimum |
| `compensationCurrency` | Compensation Currency |
| `changeType` | Change Type |
| `url` | Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/meta-careers-jobs-teams-and-compensation-tracker.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
