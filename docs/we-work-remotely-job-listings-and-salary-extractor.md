# We Work Remotely Job Listings & Salary Extractor: free n8n workflow

A free n8n workflow that runs the [We Work Remotely Job Listings & Salary Extractor](https://apify.com/dataspryva/we-work-remotely-job-listings-and-salary-extractor) Apify Actor and returns `title`, `company`, `category`, `salary`, `postedAt` and more as clean, deduped rows for Google Sheets or your next node.

- Job: We Work Remotely job listings scraper
- Platform: We Work Remotely
- Workflow file: [workflows/we-work-remotely-job-listings-and-salary-extractor.json](../workflows/we-work-remotely-job-listings-and-salary-extractor.json) (import link: `https://scraperfinder.com/n8n/we-work-remotely-job-listings-and-salary-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/we-work-remotely-job-listings-and-salary-extractor/
- Actor: https://apify.com/dataspryva/we-work-remotely-job-listings-and-salary-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/we-work-remotely-job-listings-and-salary-extractor/

## Watch the Short

- [Stop copying remote salaries; put roles in one sheet](https://www.youtube.com/shorts/aJWSYR7WvXE)

## What it does

Collect every live We Work Remotely job from 12 official RSS feeds — parsed salary ranges, applicant regions and countries, skills, full descriptions, company profiles, accurate listing dates. No login or proxy.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | browse | What to scrape. browse reads category feeds, search filters the full current inventory, byUrls accepts We Work Remotely links. |
| `categories` | array | no | [] | One or more categories. Leave empty to collect every category (recommended for the full inventory). |
| `searchTerm` | string | no |  | Words to match in the title, company, category or description. All words must match. Required in search mode. |
| `startUrls` | array | no | [] | Job, category, search, company or listing URLs. Mix freely. (mode=byUrls) |
| `employmentTypes` | array | no | [] | Employment types to keep. Leave empty for all. We Work Remotely publishes Full-Time and Contract roles. |
| `regions` | array | no | [] | Keep jobs open to one or more regions. Jobs open worldwide always match. Leave empty for all. |
| `countries` | array | no | [] | Keep jobs open to one or more countries (ISO-2 codes). Jobs open worldwide always match. Leave empty for all. |
| `postedWithin` | string | no | any | Keep jobs listed within this window. The listing date is the current (renewed) date, not the original post date. |
| `minSalary` | integer | no |  | Minimum annualized salary in USD. Jobs without a disclosed salary are kept unless requireSalary is on. Published currencies are not converted. |
| `maxSalary` | integer | no |  | Maximum annualized salary in USD. Jobs without a disclosed salary are kept unless requireSalary is on. Published currencies are not converted. |
| `requireSalary` | boolean | no | false | Only keep jobs with a confidently parsed salary range. Off by default so jobs that do not disclose pay are not lost. |
| `includeDescription` | boolean | no | true | Include the full description HTML and text. Salary is parsed even when this is off. |

6 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "categories": [
    "remote-full-stack-programming-jobs"
  ],
  "includeCompanyProfile": false,
  "maxItems": 25,
  "mode": "browse"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.3.1:

| Field | Label |
|---|---|
| `title` | Title |
| `company` | Company |
| `category` | Category |
| `salary` | Salary |
| `postedAt` | Posted At |
| `url` | Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/we-work-remotely-job-listings-and-salary-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
