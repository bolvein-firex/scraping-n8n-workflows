# Google X-Ray Lead Finder: LinkedIn & GitHub Leads: free n8n workflow

A free n8n workflow that runs the [Google X-Ray Lead Finder: LinkedIn & GitHub Leads](https://apify.com/xyrelith-data/google-xray-lead-finder) Apify Actor and returns `mode`, `name`, `headline`, `company`, `followerCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google X-Ray lead
- Platform: LinkedIn
- Workflow file: [workflows/google-x-ray-lead-finder-linkedin-and-github-leads.json](../workflows/google-x-ray-lead-finder-linkedin-and-github-leads.json) (import link: `https://scraperfinder.com/n8n/google-x-ray-lead-finder-linkedin-and-github-leads.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-x-ray-lead-finder-linkedin-and-github-leads/
- Actor: https://apify.com/xyrelith-data/google-xray-lead-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-x-ray-lead-finder-linkedin-and-github-leads/

## What it does

Build Google x-ray queries for LinkedIn people and companies, GitHub developers and German-style Impressum pages, then parse each hit into a lead row with name, headline, company, location, profile URL and snippet.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | linkedinPeople | Choose a ready-made x-ray target or write your own Google query. |
| `maxResultsPerQuery` | integer | no | 25 | How many Google hits to read per query. Google exposes roughly 300 results per query, so values above 300 are not useful. |
| `maxItems` | integer | no | 100 | Stop after this many lead rows across all generated queries. |
| `countryCode` | string | no | us | Google domain and country signal for the search. LinkedIn and GitHub results are global, but this changes ranking and language of the results page. |
| `languageCode` | string | no |  | Language of the Google results page. Leave empty to use English. This does not filter the language of the profile itself. |
| `dedupe` | boolean | no | true | Keep one row per profile or Impressum URL when several queries find the same lead. |
| `enrichProfiles` | boolean | no | false | Optional. Opens each public LinkedIn profile page (no login or cookies) and adds structured experience, education, public skills, follower count and connections. |
| `maxProfilesToEnrich` | integer | no | 25 | How many lead rows to enrich when the option above is on. Only used when public profile enrichment is enabled. |
| `jobTitle` | string | no |  | LinkedIn people mode: the role you are looking for, e.g. machine learning engineer or head of sales. Keep it short; Google matches the words on the public profile. |
| `company` | string | no |  | LinkedIn people mode: only profiles that mention this company, e.g. Stripe. For several companies, separate them with commas. |
| `keywords` | string | no |  | LinkedIn people, LinkedIn companies and GitHub mode: comma-separated words or phrases that should appear in the result, e.g. fintech, python. |
| `location` | string | no |  | LinkedIn people, LinkedIn companies and GitHub mode: a city, region or country, e.g. Berlin or Greater London. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxResultsPerQuery": 3,
  "maxItems": 25,
  "countryCode": "de",
  "maxProfilesToEnrich": 3,
  "jobTitle": "machine learning engineer",
  "location": "Berlin",
  "mode": "linkedinPeople"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 0.2.1:

| Field | Label |
|---|---|
| `mode` | Mode |
| `name` | Name |
| `headline` | Headline |
| `company` | Company |
| `location` | Location |
| `profileUrl` | Profile Url |
| `platform` | Platform |
| `jobTitle` | Job Title |
| `seniority` | Seniority |
| `jobFunction` | Job Function |
| `followerCount` | Follower Count |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-x-ray-lead-finder-linkedin-and-github-leads.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
