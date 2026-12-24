# Remotive, RemoteOK & WWR Remote Job Finder: free n8n workflow

A free n8n workflow that runs the [Remotive, RemoteOK & WWR Remote Job Finder](https://apify.com/dataspryva/remotive-remote-job-listings-extractor) Apify Actor and returns `title`, `source`, `companyName`, `category`, `salary` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Remotive, RemoteOK
- Platform: Remotive,
- Workflow file: [workflows/remotive-remote-job-listings-extractor.json](../workflows/remotive-remote-job-listings-extractor.json) (import link: `https://scraperfinder.com/n8n/remotive-remote-job-listings-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/remotive-remote-job-listings-extractor/
- Actor: https://apify.com/dataspryva/remotive-remote-job-listings-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/remotive-remote-job-listings-extractor/

## Watch the Short

- [Put open source roles in one hiring sheet](https://www.youtube.com/shorts/AjZAnkYAjJE)

## What it does

Search remote jobs across Remotive, RemoteOK, We Work Remotely, Himalayas, Jobicy and Working Nomads by keyword, category, location, type, seniority, skills or recency, or look up jobs by ID or URL. Get company, salary, tags, dates, full descriptions and apply links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | browse | Browse the catalog or search with a keyword. Both modes accept all filters and paginate the public result pages. |
| `query` | string | no |  | Keyword matched by Remotive against job titles and descriptions. Leave blank to browse. Old inputs that use 'search' or 'keyword' still work. |
| `category` | string | no |  | Keep jobs from one Remotive category. Legacy slugs such as software-dev are mapped automatically. |
| `location` | string | no |  | Keep jobs whose candidate location includes this country or region, e.g. USA, Europe, Worldwide, Germany. Any Remotive location facet is accepted. |
| `jobType` | string | no |  | Keep one employment type. Legacy labels such as Full-time, full_time and Full Time are accepted. |
| `seniority` | string | no |  | Keep one career level. Legacy labels such as Midweight, Director and Any are mapped automatically. |
| `language` | string | no |  | Keep listings written in one language. Use an ISO 639-1 code such as en, de, fr, es, pt or ja. |
| `skills` | array | no | [] | Keep jobs tagged with these skills, e.g. python, react, sql. Combine with 'Skill matching' to require any or all of them. |
| `skillMatch` | string | no | any | Return jobs that match any listed skill, or only jobs that carry every listed skill. |
| `postedWithinDays` | integer | no | 0 | Keep jobs published within this many days. 0 disables the filter. |
| `salaryDisclosedOnly` | boolean | no | false | Keep only listings that show a salary range. |
| `excludeKeywords` | array | no | [] | Drop jobs whose title or company contains any of these words, e.g. senior, manager, commission. |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `title` | Title |
| `source` | Source |
| `companyName` | Company Name |
| `category` | Category |
| `location` | Location |
| `jobType` | Job Type |
| `salary` | Salary |
| `publicationDate` | Publication Date |
| `jobUrl` | Job Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/remotive-remote-job-listings-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
