# Google Careers Job Openings & Salary Extractor: free n8n workflow

A free n8n workflow that runs the [Google Careers Job Openings & Salary Extractor](https://apify.com/crawlyth-forge/google-careers-jobs) Apify Actor and returns `title`, `company`, `salaryMin`, `salaryMax`, `salaryCurrency` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google careers job openings scraper
- Platform: Google
- Workflow file: [workflows/google-careers-job-openings-and-salary-extractor.json](../workflows/google-careers-job-openings-and-salary-extractor.json) (import link: `https://scraperfinder.com/n8n/google-careers-job-openings-and-salary-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-careers-job-openings-and-salary-extractor/
- Actor: https://apify.com/crawlyth-forge/google-careers-jobs
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-careers-job-openings-and-salary-extractor/

## What it does

Extract Google Careers job openings by keyword, location, team, type, experience or degree. Get qualifications, responsibilities, salary, apply links, full pagination and monitor mode for new postings.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | `search` collects the current result set. `monitor` keeps a state record in the key-value store and emits only postings that were not emitted by an earlier run with the same… |
| `searchQuery` | string | no | software engineer | Free-text keyword matched against job titles and descriptions, e.g. `software engineer`, `data scientist`, `UX designer`. |
| `locations` | array | no | ["United States"] | City, region or country names accepted by Google Careers, e.g. `United States`, `London, UK`, `Bengaluru, India`. Multiple values are combined with OR. |
| `locationDistanceMiles` | integer | no |  | Optional radius around each location. Google's default is 50 miles; only sent when at least one location is set. |
| `remoteOnly` | boolean | no | false | Keep only postings marked remote eligible by Google Careers. |
| `sortBy` | string | no | relevance | Relevance (Google's default) or posting date, newest first. Monitor mode always uses date so the watermark stays valid. |
| `categories` | array | no | [] | Google job families. Multiple values are combined with OR. |
| `companies` | array | no | [] | Google organizations that publish roles on Google Careers. |
| `employmentTypes` | array | no | [] | Full-time, part-time, temporary or intern roles. |
| `experienceLevels` | array | no | [] | Google's career levels, from internships to director and above. |
| `degrees` | array | no | [] | Degree level accepted or pursued by the role. |
| `skills` | array | no | [] | Free-text skills matched by Google Careers, e.g. `python`, `kubernetes`, `figma`. Multiple values are combined with OR. |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `jobId` | Job Id |
| `title` | Title |
| `company` | Company |
| `primaryLocation` | Primary Location |
| `experienceLevel` | Experience Level |
| `salaryMin` | Salary Min |
| `salaryMax` | Salary Max |
| `salaryCurrency` | Salary Currency |
| `remoteEligible` | Remote Eligible |
| `postedAt` | Posted At |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-careers-job-openings-and-salary-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
