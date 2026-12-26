# Google Partners & Developer Groups Directory: free n8n workflow

A free n8n workflow that runs the [Google Partners & Developer Groups Directory](https://apify.com/xyrelith-data/google-partners-directory) Apify Actor and returns `name`, `country`, `website`, `premier`, `profileUrl` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google partners
- Platform: Google
- Workflow file: [workflows/google-partners-and-developer-groups-directory.json](../workflows/google-partners-and-developer-groups-directory.json) (import link: `https://scraperfinder.com/n8n/google-partners-and-developer-groups-directory.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-partners-and-developer-groups-directory/
- Actor: https://apify.com/xyrelith-data/google-partners-directory
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-partners-and-developer-groups-directory/

## What it does

Search Google Ads partner agencies, Google Cloud partners and Google Developer Groups chapters, with certifications, tiers, competencies, addresses and events.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | adsPartners | Which Google public directory to scrape. Each mode reads its own input block below. |
| `maxItems` | integer | no | 3 | Stop after this many records. The Ads directory paginates in blocks of 100 and the Google Cloud Partner Finder returns at most 30 partners per filter combination. |
| `adsCountry` | string | no | any | Two-letter country code of any agency office. Leave as Any country to scan the whole directory. |
| `adsCertification` | string | no | any | Keep only agencies certified in this Google Ads area. Certifications combine with the other Ads filters (AND). |
| `adsPremierOnly` | boolean | no | false | Keep only Google Premier Partners (the top tier, about 14% of the directory). |
| `adsCompanyName` | string | no |  | Optional name filter, case-insensitive partial match. Example: `Devoteam`. |
| `cloudKeyword` | string | no |  | Free-text search over Google Cloud partner names, taglines and descriptions. Leave empty to list the top partners for the selected filters. |
| `cloudCountry` | string | no | any | Country where the partner has an office. Leave as Any country to use the default global ranking. |
| `cloudCompetency` | string | no | any | Verified Google Cloud competency. Each option includes its level (Competency or Advanced Competency). |
| `cloudIndustry` | string | no | any | Industry competency of the partner. |
| `cloudTier` | string | no | any | Partner tier and program path (Select, Premier or Diamond). |
| `cloudProgram` | string | no | any | Specialized Google Cloud partner program, such as Resellers, Distributors or a Google Cloud Ready program. |

6 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "adsPartners"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 3, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `name` | Name |
| `country` | Country |
| `website` | Website |
| `premier` | Premier |
| `profileUrl` | Profile Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-partners-and-developer-groups-directory.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
