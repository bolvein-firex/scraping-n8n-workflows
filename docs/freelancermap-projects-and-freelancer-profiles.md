# Freelancermap Projects & Freelancer Profiles: free n8n workflow

A free n8n workflow that runs the [Freelancermap Projects & Freelancer Profiles](https://apify.com/xyrelith-data/freelancermap-it-projects-and-freelancer-finder) Apify Actor and returns `title`, `name`, `headline`, `company`, `city` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Freelancermap projects
- Platform: Freelancermap
- Workflow file: [workflows/freelancermap-projects-and-freelancer-profiles.json](../workflows/freelancermap-projects-and-freelancer-profiles.json) (import link: `https://scraperfinder.com/n8n/freelancermap-projects-and-freelancer-profiles.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/freelancermap-projects-and-freelancer-profiles/
- Actor: https://apify.com/xyrelith-data/freelancermap-it-projects-and-freelancer-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/freelancermap-projects-and-freelancer-profiles/

## What it does

Scrape freelancermap IT projects and freelancer profiles by keyword, category, country, contract and remote filters. Returns skills, budgets, rates, descriptions, history and contact details.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | projectSearch | What to fetch. |
| `searchQueries` | array | no | [] | One or more keywords, job titles or technologies. Each query is searched separately and its results are merged (mode=projectSearch/freelancerSearch). |
| `startUrls` | array | no | [] | Optional freelancermap search URLs (filters in the URL are copied) or direct project/profile URLs, as {"url": "..."} entries. |
| `category` | string | no |  | Restrict results to one of freelancermap's professional fields (mode=projectSearch/freelancerSearch). |
| `country` | string | no |  | Restrict projects or freelancers to a country (mode=projectSearch/freelancerSearch). |
| `city` | string | no |  | City name, e.g. Berlin, London or Dublin (mode=projectSearch/freelancerSearch). Combine with radiusKm for a wider catchment area. |
| `radiusKm` | integer | no |  | Search radius around the city (mode=projectSearch/freelancerSearch). Only used together with city. |
| `industry` | string | no |  | Restrict projects to a client industry (mode=projectSearch). |
| `remoteType` | string | no |  | On-site, hybrid (any partial remote share) or fully remote projects (mode=projectSearch). |
| `contractType` | string | no |  | Freelance, permanent-position or agency/employee-leasing projects (mode=projectSearch). |
| `sortBy` | string | no | newest | Result ordering. Recently-updated and lowest-rate sorting apply to freelancer profiles; projects fall back to newest (mode=projectSearch/freelancerSearch). |
| `postedWithinDays` | integer | no |  | Only projects published within this many days (mode=projectSearch). |

23 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "python"
  ],
  "includeDetails": false,
  "maxItems": 25,
  "mode": "projectSearch"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `title` | Title |
| `name` | Name |
| `headline` | Headline |
| `company` | Company |
| `city` | City |
| `country` | Country |
| `contractType` | Contract Type |
| `remoteType` | Remote Type |
| `rate` | Rate |
| `budgetAmount` | Budget Amount |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/freelancermap-projects-and-freelancer-profiles.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
