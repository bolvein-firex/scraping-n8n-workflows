# Global Hospitality Job Finder: Hcareers, Poached & More: free n8n workflow

A free n8n workflow that runs the [Global Hospitality Job Finder: Hcareers, Poached & More](https://apify.com/dataspryva/hcareers-hotel-and-restaurant-job-finder) Apify Actor and returns `source`, `title`, `employer`, `location`, `category` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Global hospitality job
- Platform: Hcareers
- Workflow file: [workflows/hcareers-hotel-and-restaurant-job-finder-by-category.json](../workflows/hcareers-hotel-and-restaurant-job-finder-by-category.json) (import link: `https://scraperfinder.com/n8n/hcareers-hotel-and-restaurant-job-finder-by-category.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/hcareers-hotel-and-restaurant-job-finder-by-category/
- Actor: https://apify.com/dataspryva/hcareers-hotel-and-restaurant-job-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/hcareers-hotel-and-restaurant-job-finder-by-category/

## Watch the Short

- [Find hotel leads from public job listings](https://www.youtube.com/shorts/EHgzKl4Rzzw)

## What it does

Scrape hospitality jobs from Hcareers, Poached, CoolWorks, Hospitality Online and Hozpitality by keyword, location, category, brand or pay. Returns full descriptions, pay, employment types, employer details and apply links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `keywords` | string | no |  | Free-text search terms (job title, skill, employer/brand name). Leave empty to browse by category/state/brand only. (mode=search) |
| `location` | string | no |  | City, region, or landmark to search near (e.g. `New York, NY`, `Miami Beach`). (mode=search) |
| `state` | string | no |  | Restrict to a US state or Canadian province. Oregon, Puerto Rico and Quebec are kept for older saved tasks; they have no current Hcareers postings. (mode=search) |
| `category` | string | no |  | Restrict to a specific hospitality job category. (mode=search) |
| `brand` | string | no |  | Restrict to jobs at properties of a specific hotel brand or group. (mode=search) |
| `remoteOnly` | boolean | no | false | Only remote-eligible positions. On its own this uses Hcareers' dedicated remote list; combined with other filters it keeps only remote matches of the combined search. (mode=search) |
| `employmentTypes` | array | no | [] | Keep only jobs whose listing badges match one of the selected types. (mode=search) |
| `jobUrls` | array | no | [] | Direct Hcareers job posting URLs or job IDs, e.g. `https://www.hcareers.com/jobs/4239412-bell-person` or `4239412`. |
| `employerUrls` | array | no | [] | Hcareers employer profile URLs or slugs, e.g. `https://www.hcareers.com/omni-hotels-resorts` or `grand-casinos`. |
| `includeEmployerJobs` | boolean | no | true | Also collect each employer's open job postings beside its profile. (mode=employers) |
| `fetchFullDescription` | boolean | no | true | In mode=search, visit each job's detail page for the full description, pay, apply link, photos and property profile. Always on for mode=allJobs and mode=byUrls. (mode=search) |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "keywords": "chef",
  "mode": "search",
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 24, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Title |
| `employer` | Employer |
| `location` | Location |
| `category` | Category |
| `employmentType` | Employment Type |
| `payRange` | Pay Range |
| `jobUrl` | Job Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/hcareers-hotel-and-restaurant-job-finder-by-category.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
