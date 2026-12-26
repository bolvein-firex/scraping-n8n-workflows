# Amazon Careers Openings Explorer: Pay Ranges, Locations & Teams: free n8n workflow

A free n8n workflow that runs the [Amazon Careers Openings Explorer: Pay Ranges, Locations & Teams](https://apify.com/xyrelith-data/amazon-jobs-scraper) Apify Actor and returns `title`, `companyName`, `salaryMin`, `salaryMax`, `salaryCurrency` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Amazon careers openings explorer
- Platform: Amazon
- Workflow file: [workflows/amazon-careers-openings-explorer-pay-ranges-locations-and-teams.json](../workflows/amazon-careers-openings-explorer-pay-ranges-locations-and-teams.json) (import link: `https://scraperfinder.com/n8n/amazon-careers-openings-explorer-pay-ranges-locations-and-teams.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/amazon-careers-openings-explorer-pay-ranges-locations-and-teams/
- Actor: https://apify.com/xyrelith-data/amazon-jobs-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/amazon-careers-openings-explorer-pay-ranges-locations-and-teams/

## What it does

Scrape every open Amazon, AWS, Twitch and subsidiary role from amazon.jobs. Filter by country, state, city, category, business unit, team, schedule and age, with full descriptions, qualifications, every location and published pay ranges.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search the live Amazon.jobs index, or fetch exact jobs by numeric ID / URL. |
| `keywords` | array | no | ["software engineer"] | One Amazon.jobs search per keyword (title and description text). Leave empty to scan every open job that matches the filters below. |
| `jobIds` | array | no | [] | Amazon numeric job IDs or amazon.jobs job URLs (mode=jobDetails). Examples: 10573768 or `https://www.amazon.jobs/en/jobs/10573768/software-engineer-i.` |
| `countries` | array | no | [] | Keep jobs in these countries (ISO3). Leave empty for all countries. |
| `states` | array | no | [] | Keep jobs in these normalized state or region names, exactly as Amazon writes them (e.g. Washington, Bavaria, Karnataka, Ontario). Leave empty for all states. |
| `cities` | array | no | [] | Keep jobs in these city names, exactly as Amazon writes them (e.g. Seattle, Bengaluru, London). Leave empty for all cities. |
| `locationQuery` | string | no |  | A city or place name used for a radius search, e.g. Seattle, Berlin or San Francisco, CA. Resolved to coordinates through Amazon.jobs' public location service; falls back to exact… |
| `radiusKm` | integer | no | 50 | Radius around locationQuery, in kilometres. Ignored when locationQuery is empty. |
| `jobCategories` | array | no | [] | Keep jobs in these Amazon job categories. Amazon's 37 categories. Leave empty for all categories. |
| `businessCategories` | array | no | [] | Keep jobs in these Amazon business units (AWS, retail, advertising, devices, subsidiaries and more). |
| `teams` | array | no | [] | Keep jobs tagged with these Amazon team labels (optional_search_labels), e.g. aws.team-sde-primary or operations.team-infrastructure. Leave empty for all teams. |
| `scheduleType` | string | no | any | Amazon schedule type. Part-time includes part-time, reduced-time and flex-time variants. |

15 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "countries": [
    "USA"
  ],
  "includeDetails": false,
  "maxItems": 25,
  "mode": "search",
  "locationQuery": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `title` | Title |
| `companyName` | Company Name |
| `businessCategory` | Business Category |
| `scheduleType` | Schedule Type |
| `normalizedLocation` | Normalized Location |
| `postedDate` | Posted Date |
| `salaryMin` | Salary Min |
| `salaryMax` | Salary Max |
| `salaryCurrency` | Salary Currency |
| `jobUrl` | Job Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/amazon-careers-openings-explorer-pay-ranges-locations-and-teams.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
