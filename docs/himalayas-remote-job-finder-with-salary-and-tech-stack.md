# Himalayas, Arc.dev & More Remote Tech Jobs with Salaries: free n8n workflow

A free n8n workflow that runs the [Himalayas, Arc.dev & More Remote Tech Jobs with Salaries](https://apify.com/vexaloom-labs/himalayas-remote-job-finder-with-salary-and-tech) Apify Actor and returns `title`, `source`, `salaryMin`, `salaryMax`, `salaryPeriod` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Himalayas, Arc.dev
- Platform: Himalayas
- Workflow file: [workflows/himalayas-remote-job-finder-with-salary-and-tech-stack.json](../workflows/himalayas-remote-job-finder-with-salary-and-tech-stack.json) (import link: `https://scraperfinder.com/n8n/himalayas-remote-job-finder-with-salary-and-tech-stack.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/himalayas-remote-job-finder-with-salary-and-tech-stack/
- Actor: https://apify.com/vexaloom-labs/himalayas-remote-job-finder-with-salary-and-tech
- Agent skill for the same Actor: https://scraperfinder.com/skills/himalayas-remote-job-finder-with-salary-and-tech-stack/

## Watch the Short

- [Build your remote role shortlist before lunch](https://www.youtube.com/shorts/OwuknGY8obI)

## What it does

Search remote tech roles on Himalayas, Arc.dev, Remote OK, We Work Remotely, Remotive, Jobicy and Working Nomads. Filter by keyword, company, tech, country, seniority, type or salary for pay bands, annualised pay, skills, tags and apply links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchJobs | What to scrape. `searchJobs` runs a keyword search with filters. `browseAll` walks the newest-updated feed. `byCompany` returns a company's open roles. |
| `source` | string | no | himalayas | Which job board to read. Himalayas is the default and keeps the original behavior. Arc.dev adds remote developer roles; Remote OK, We Work Remotely, Remotive, Jobicy and Working… |
| `searchQuery` | string | no |  | Free-text keyword search (mode=searchJobs). Leave blank to page through the newest searchable listings. Himalayas caps keyword searches at 5,000 results. |
| `companySlug` | string | no |  | Canonical company slug or Himalayas company URL, e.g. `stripe` or `https://himalayas.app/companies/stripe`. Comma-separate several slugs, e.g. `stripe,vercel`. |
| `jobUrls` | array | no | [] | Himalayas job page URLs, e.g. `https://himalayas.app/companies/stripe/jobs/senior-engineer`. Closed or invalid URLs are skipped. |
| `country` | string | no |  | Only jobs open to this country. Leave blank for any country. Worldwide jobs are included unless Exclude worldwide is on. |
| `worldwide` | boolean | no | false | Only jobs with no country restrictions. Overrides the country filter. |
| `excludeWorldwide` | boolean | no | false | When a country is set, exclude jobs that are open worldwide. Requires country. |
| `seniority` | array | no | [] | Keep jobs at any of these seniority levels: Entry-level, Junior, Mid-level, Senior, Lead, Intern, Student, Manager, Director, Executive. Leave empty for all levels. |
| `employmentType` | string | no |  | Keep jobs of this employment type. Leave blank for all types. |
| `tech` | string | no |  | Technology filter (mode=searchByTech or as a shared tech-stack filter). Arc.dev maps each value to its technology category; other boards match the tech tags, categories or skills… |
| `timezone` | string | no |  | Keep jobs that accept this UTC offset, e.g. `-5`, `UTC-5` or `UTC+05:30`. Leave blank for any timezone. |

13 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "software engineer",
  "maxItems": 25,
  "mode": "searchJobs"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.2:

| Field | Label |
|---|---|
| `title` | Title |
| `source` | Source |
| `company` | Company |
| `employmentType` | Employment Type |
| `seniority` | Seniority |
| `salaryMin` | Salary Min |
| `salaryMax` | Salary Max |
| `salaryPeriod` | Salary Period |
| `salaryCurrency` | Salary Currency |
| `salaryAnnualMin` | Salary Annual Min |
| `salaryAnnualMax` | Salary Annual Max |
| `location` | Location |
| `skills` | Skills |
| `postedAt` | Posted At |
| `jobUrl` | Job Url |
| `salaryRange` | Salary Range |
| `postedDate` | Posted Date |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/himalayas-remote-job-finder-with-salary-and-tech-stack.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
