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
| `mode` | string | yes | search | What to fetch. `search` browses or searches with the filters; `allJobs` walks the source's full open-job index; `byUrls` fetches specific job postings; `employers` reads Hcareers… |
| `source` | string | no | hcareers | Which hospitality job board to read. Choose 'auto' in mode=byUrls to route a mixed list of pasted URLs to each board automatically. |
| `keywords` | string | no |  | Free-text search terms (job title, skill, employer/brand name). Leave empty to browse by category/state/brand/filters. |
| `location` | string | no |  | City, state/province, region or country to search near (e.g. `New York, NY`, `Miami Beach`, `London`, `United Arab Emirates`). |
| `state` | string | no |  | Restrict to a US state or Canadian province (Hcareers, CoolWorks, Poached and Hospitality Online; Hozpitality uses country pages). |
| `category` | string | no |  | Restrict to a hospitality job category. Hcareers categories use the site's own taxonomy; Poached categories match its job-card sections; CoolWorks, Hospitality Online and… |
| `brand` | string | no |  | Restrict to jobs at properties of a hotel brand or group. Hcareers uses its brand filter; other sources match the employer/brand name. |
| `remoteOnly` | boolean | no | false | Only remote-eligible positions. On Hcareers without other filters this uses the site's dedicated remote list; elsewhere it keeps records marked remote. |
| `employmentTypes` | array | no | [] | Keep only jobs matching one of the selected employment types (matched across each source's full-time/part-time/seasonal/contract labels). |
| `minPay` | integer | no |  | Keep jobs whose posted minimum pay is at least this amount (in the source's posted currency and period). Jobs without posted pay pass through, per the actor's filter convention. |
| `maxPay` | integer | no |  | Keep jobs whose posted maximum pay is at most this amount (in the source's posted currency and period). Jobs without posted pay pass through, per the actor's filter convention. |
| `jobUrls` | array | no | [] | Direct job posting URLs (or Hcareers numeric job IDs), e.g. `https://www.hcareers.com/jobs/4239412-bell-person`, `https://poachedjobs.com/jobs/...`… |

5 more optional fields on the Actor's Input tab.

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
