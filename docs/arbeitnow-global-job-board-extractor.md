# Arbeitnow Global Job Board Extractor: free n8n workflow

A free n8n workflow that runs the [Arbeitnow Global Job Board Extractor](https://apify.com/vexaloom-labs/arbeitnow-global-job-board-extractor) Apify Actor and returns `title`, `company`, `location`, `remote`, `jobTypes` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Arbeitnow global job board scraper
- Platform: Arbeitnow
- Workflow file: [workflows/arbeitnow-global-job-board-extractor.json](../workflows/arbeitnow-global-job-board-extractor.json) (import link: `https://scraperfinder.com/n8n/arbeitnow-global-job-board-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/arbeitnow-global-job-board-extractor/
- Actor: https://apify.com/vexaloom-labs/arbeitnow-global-job-board-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/arbeitnow-global-job-board-extractor/

## Watch the Short

- [Put growth roles in one sheet](https://www.youtube.com/shorts/PzTPHQU9U8g)

## What it does

Collect current Arbeitnow job listings worldwide, filtered by keyword, category tag or remote-only status, with company, location and job type for each role.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | Choose how to find jobs. Search uses Arbeitnow's own search and filters; By URLs reads the exact listing pages you paste. |
| `searchQuery` | string | no |  | Keyword matched by Arbeitnow's search across job title, company and description (e.g. "python developer", "data engineer", "sales"). |
| `category` | string | no | any | Use one of Arbeitnow's own topic, city or collection pages, such as Python, Berlin, Remote, Visa sponsorship or English speaking. Choose 'Any' for no category filter. |
| `tags` | array | no |  | Keep jobs carrying every tag listed here (case-insensitive), e.g. ["Software Development", "Remote"]. Tags are Arbeitnow's category/tech labels, not free-text keywords. |
| `companies` | array | no |  | Keep jobs from these companies. Accepts company names, company slugs or company page URLs, e.g. ["Zattoo", "`https://www.arbeitnow.com/jobs/companies/n8n"].` Any match is kept. |
| `location` | string | no |  | Keep jobs whose location text contains this phrase (case-insensitive), e.g. "Berlin", "Munich" or "Germany". Leave blank for any location. |
| `urls` | array | no |  | Used only in 'Scrape these job URLs' mode. Paste full Arbeitnow job links, e.g. `https://www.arbeitnow.com/jobs/companies/zattoo/senior-backend-engineer-python-berlin-435689.` |
| `remote` | boolean | no | false | Only return jobs that Arbeitnow flags as remote. Arbeitnow's flag is sparse; the Remote category also finds jobs whose location or title says remote. |
| `jobTypes` | array | no |  | Keep jobs whose employment labels contain any of these phrases, e.g. ["Full Time"], ["Internship"], ["Werkstudent"], ["Freelance"]. Leave empty for all types. |
| `datePosted` | string | no | 7d | Arbeitnow's feed holds roughly the last seven days of jobs. Choose a shorter window for fresher listings. |
| `sortBy` | string | no | newest | Newest returns the most recently posted jobs first. Relevance uses Arbeitnow's keyword ranking when a search query is set. |
| `includeDetails` | boolean | no | false | Open each selected job page to add the company logo, expiry date, employment type and curated benefits (visa sponsorship, relocation, English-friendly). Slower but richer. |

1 more optional field on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "python developer",
  "maxItems": 25,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `title` | Title |
| `company` | Company |
| `location` | Location |
| `remote` | Remote |
| `jobTypes` | Job Types |
| `postedAt` | Posted At |
| `applyUrl` | Apply Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/arbeitnow-global-job-board-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
