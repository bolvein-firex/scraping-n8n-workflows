# UK Osteopath Register (GOsC) Scraper: free n8n workflow

A free n8n workflow that runs the [UK Osteopath Register (GOsC) Scraper](https://apify.com/vexaloom-labs/general-osteopathic-council-register-scraper) Apify Actor and returns `name`, `registrationNumber`, `practisingStatus`, `statusCategory`, `isPractising` and more as clean, deduped rows for Google Sheets or your next node.

- Job: UK osteopath register scraper
- Platform: UK
- Workflow file: [workflows/uk-osteopath-register-gosc-scraper.json](../workflows/uk-osteopath-register-gosc-scraper.json) (import link: `https://scraperfinder.com/n8n/uk-osteopath-register-gosc-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/uk-osteopath-register-gosc-scraper/
- Actor: https://apify.com/vexaloom-labs/general-osteopathic-council-register-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/uk-osteopath-register-gosc-scraper/

## What it does

Search the General Osteopathic Council's official UK osteopath register by exact surname, town, postcode or registration number. Get practising status, regulatory notices, qualifications, every practice contact and optional distance.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Choose how to query the register. |
| `surname` | string | no |  | Exact surname as held by the register, case-insensitive (for example Smith). Partial surnames such as Smit do not match. |
| `location` | string | no |  | Exact town, county or country name, or a UK postcode/outcode such as SW1A 1AA or SW1A. Town names must match the register's own location labels. |
| `radius` | string | no | 10mi | Radius used when location is a UK postcode or outcode. Town and county searches use the register's own boundary. |
| `firstName` | string | no |  | Optional case-insensitive contains filter applied to the first-name part of the register name. |
| `disabilityAccess` | boolean | no | false | Only return osteopaths whose practice reports disabled access. Partial access counts as access, matching the register's own filter. |
| `homeVisit` | boolean | no | false | Only return osteopaths whose practice reports home visits. |
| `welshSpoken` | boolean | no | false | Only return osteopaths whose practice reports that Welsh is spoken. |
| `status` | string | no |  | Optional exact status filter applied after each register entry is read. Leave blank for every status. |
| `registeredAfter` | string | no |  | Optional ISO date (YYYY-MM-DD). Only return entries whose date of registration is on or after this date. |
| `registeredBefore` | string | no |  | Optional ISO date (YYYY-MM-DD). Only return entries whose date of registration is on or before this date. |
| `qualificationContains` | string | no |  | Optional case-insensitive text filter over the published qualifications, for example Ost or DO. |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "surname": "Smith",
  "registrationNumbers": [
    "1766"
  ],
  "maxItems": 25,
  "mode": "search",
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `name` | Name |
| `registrationNumber` | Registration Number |
| `practisingStatus` | Practising Status |
| `statusCategory` | Status Category |
| `isPractising` | Is Practising |
| `primaryPracticeName` | Primary Practice Name |
| `distanceMiles` | Distance Miles |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/uk-osteopath-register-gosc-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
