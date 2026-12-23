# GitLab Careers Job Listings & Company Profile Extractor: free n8n workflow

A free n8n workflow that runs the [GitLab Careers Job Listings & Company Profile Extractor](https://apify.com/dataspryva/gitlab-careers-job-listings-and-company-profile) Apify Actor and returns `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` and more as clean, deduped rows for Google Sheets or your next node.

- Job: GitLab careers job listings scraper
- Platform: GitLab
- Workflow file: [workflows/gitlab-careers-job-listings-and-company-profile-extractor.json](../workflows/gitlab-careers-job-listings-and-company-profile-extractor.json) (import link: `https://scraperfinder.com/n8n/gitlab-careers-job-listings-and-company-profile-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/gitlab-careers-job-listings-and-company-profile-extractor/
- Actor: https://apify.com/dataspryva/gitlab-careers-job-listings-and-company-profile
- Agent skill for the same Actor: https://scraperfinder.com/skills/gitlab-careers-job-listings-and-company-profile-extractor/

## Watch the Short

- [Put GitLab salary data in one sheet](https://www.youtube.com/shorts/quwZz-RlL0I)

## What it does

Get every live GitLab job opening with salary ranges, department paths, divisions, offices, remote status, publish/update dates, and full descriptions, plus future-opportunity forms and a rich GitLab careers company profile.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | searchJobs | Choose how to collect GitLab data: search open roles, list all open roles, filter by department, resolve exact job IDs or URLs, list future-opportunity forms, or read the GitLab… |
| `searchQuery` | string | no |  | Keyword used by searchJobs mode. Matches the job title, company, location, requisition ID, department, and division (case-insensitive). |
| `department` | string | no |  | Keep jobs in this GitLab department or anywhere below it in the department tree. Required for byDepartment mode. |
| `division` | string | no |  | Keep jobs in one top-level GitLab division. |
| `office` | string | no |  | Keep jobs attached to this GitLab office or region. |
| `quotaCoverageType` | string | no |  | Keep sales roles with this quota-coverage classification. Jobs without a quota classification are excluded when this filter is set. |
| `includeFutureOpportunities` | boolean | no | false | Also include GitLab's expression-of-interest forms for future roles when listing open jobs. |
| `jobIds` | array | no |  | Exact Greenhouse job IDs for byJobIds mode. Both GitLab boards are checked. |
| `jobUrls` | array | no |  | Exact Greenhouse job URLs for byJobUrls mode. Accepts job-boards.greenhouse.io and boards.greenhouse.io links for the gitlab and gitlabcrm boards. |
| `locationContains` | string | no |  | Optional case-insensitive location substring filter, for example Italy, Remote, EMEA, or United States. |
| `remoteOnly` | boolean | no | false | Keep only postings whose location is listed as remote. |
| `publishedFrom` | string | no |  | Optional ISO date/time lower bound for firstPublishedAt. |

4 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "engineer"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 5, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `title` | Title |
| `companyName` | Company Name |
| `location` | Location |
| `workplaceType` | Workplace Type |
| `division` | Division |
| `departmentNames` | Department Names |
| `salaryMin` | Salary Min |
| `salaryMax` | Salary Max |
| `salaryCurrency` | Salary Currency |
| `url` | Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/gitlab-careers-job-listings-and-company-profile-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
