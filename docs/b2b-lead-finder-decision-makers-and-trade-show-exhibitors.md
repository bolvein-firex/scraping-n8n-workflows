# B2B Lead Finder: Decision Makers & Trade Show Exhibitors: free n8n workflow

A free n8n workflow that runs the [B2B Lead Finder: Decision Makers & Trade Show Exhibitors](https://apify.com/dataspryva/b2b-leads-finder) Apify Actor and returns `fullName`, `jobTitle`, `seniority`, `department`, `companyName` and more as clean, deduped rows for Google Sheets or your next node.

- Job: B2B lead
- Platform: B2B
- Workflow file: [workflows/b2b-lead-finder-decision-makers-and-trade-show-exhibitors.json](../workflows/b2b-lead-finder-decision-makers-and-trade-show-exhibitors.json) (import link: `https://scraperfinder.com/n8n/b2b-lead-finder-decision-makers-and-trade-show-exhibitors.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/b2b-lead-finder-decision-makers-and-trade-show-exhibitors/
- Actor: https://apify.com/dataspryva/b2b-leads-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/b2b-lead-finder-decision-makers-and-trade-show-exhibitors/

## Watch the Short

- [Build your lead list from public team pages](https://www.youtube.com/shorts/-gCEl2Gs6ME)

## What it does

Build B2B lead lists from public team pages, company registries, SEC filings and trade show exhibitor directories. Filter by title, seniority, industry, size and location, and get verified work emails, booth numbers, websites and social links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | companyLeads | Choose how to find leads: decision makers at companies, person/profile/email lookups, URL-parsed searches, or trade-show exhibitor directories. |
| `jobTitles` | array | no |  | (Lead modes) Titles to match, for example CEO, Head of Sales, Software Engineer. Synonyms such as revenue for sales are also matched. |
| `seniorities` | array | no |  | (Lead modes) Normalized seniority levels to keep. |
| `departments` | array | no |  | (Lead modes) Departments or functions to keep. |
| `companyNames` | array | no |  | Company names to resolve and scan for people, or (exhibitorList) company names to keep. |
| `pastCompanies` | array | no |  | (Lead modes) Keep people whose public profile lists one of these past employers. |
| `companyDomains` | array | no |  | Domains to scan in companyLeads/search, or (exhibitorList) only keep exhibitors whose website matches one of these domains. |
| `excludeCompanyDomains` | array | no |  | Drop leads or exhibitors from these website domains. |
| `excludeJobTitles` | array | no |  | Drop leads whose title or headline contains any of these phrases; in exhibitorList, drop matching public contacts from each exhibitor. |
| `industries` | array | no |  | Industry terms for search mode, or (exhibitorList) match exhibitor categories and descriptions. |
| `companySizes` | array | no |  | (Lead modes) Employee-count bands to keep. |
| `countries` | array | no |  | Country names or ISO codes to keep (leads and exhibitors). |

29 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "companyDomains": [
    "hubspot.com"
  ],
  "fetchDetails": false,
  "includeContacts": false,
  "maxConcurrency": 4,
  "maxLeads": 2,
  "maxPerCompany": 2,
  "maxPagesPerCompany": 4,
  "dataSources": [
    "website",
    "wikidata",
    "linkedinProfiles"
  ],
  "verifyEmails": false,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 1.0.12:

| Field | Label |
|---|---|
| `fullName` | Full Name |
| `jobTitle` | Job Title |
| `seniority` | Seniority |
| `department` | Department |
| `companyName` | Company Name |
| `companyDomain` | Company Domain |
| `eventName` | Event Name |
| `booth` | Booth |
| `city` | City |
| `country` | Country |
| `workEmail` | Work Email |
| `emailStatus` | Email Status |
| `website` | Website |
| `profileUrl` | Profile Url |
| `source` | Source |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/b2b-lead-finder-decision-makers-and-trade-show-exhibitors.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
