# German Company Register & Annual Accounts Lookup: free n8n workflow

A free n8n workflow that runs the [German Company Register & Annual Accounts Lookup](https://apify.com/crawlyth-forge/german-company-register-annual-accounts) Apify Actor and returns `companyName`, `legalForm`, `registerNumber`, `registerCourt`, `city` and more as clean, deduped rows for Google Sheets or your next node.

- Job: German company register
- Platform: German
- Workflow file: [workflows/german-company-register-and-annual-accounts-lookup.json](../workflows/german-company-register-and-annual-accounts-lookup.json) (import link: `https://scraperfinder.com/n8n/german-company-register-and-annual-accounts-lookup.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/german-company-register-and-annual-accounts-lookup/
- Actor: https://apify.com/crawlyth-forge/german-company-register-annual-accounts
- Agent skill for the same Actor: https://scraperfinder.com/skills/german-company-register-and-annual-accounts-lookup/

## What it does

Search German companies in the commercial register by name, register number, court, city or legal form, open profiles with address, purpose, capital, officers and history, and list Bundesanzeiger annual-account filings with fiscal years and dates.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch: register search, one company profile, a filing list, or annual accounts for one company. |
| `companyName` | string | no |  | Registered company name or part of it (mode=search/details/filings/accounts). Example: `Siemens Aktiengesellschaft`, `Muster Maschinenbau GmbH`. |
| `companyUrl` | string | no |  | A Handelsregister or Unternehmensregister URL for the company (mode=details). Register number, court and name are read from the URL. |
| `registerNumber` | string | no |  | Register number with or without type, e.g. `HRB 123456`, `HRA 4321`, `PR 123`, `VR 4567`, `GnR 89`. |
| `registerCourt` | string | no |  | Court name or court code, e.g. `München`, `Amtsgericht München`, `D2601`. |
| `city` | string | no |  | Filter companies by registered seat or search by city when no company name is given. |
| `federalState` | string | no | any | Restrict Handelsregister searches to one federal state. |
| `legalForm` | string | no | any | Filter by legal form. Applied to register search results and used in Handelsregister search. |
| `status` | string | no | any | Keep current companies, deleted companies, or both. |
| `includeDeleted` | boolean | no | false | Include deleted register entries in Handelsregister searches. |
| `publicationArea` | string | no | all | Bundesanzeiger/Unternehmensregister publication area. `accounting` returns annual accounts and financial reports. |
| `dateFrom` | string | no |  | Earliest publication date in `YYYY-MM-DD` format (mode=filings/accounts). |

9 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "companyName": "Siemens Aktiengesellschaft",
  "maxItems": 25,
  "includeOfficers": false,
  "includeHistory": false,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.15:

| Field | Label |
|---|---|
| `companyName` | Company Name |
| `legalForm` | Legal Form |
| `registerType` | Register Type |
| `registerNumber` | Register Number |
| `registerCourt` | Register Court |
| `city` | City |
| `status` | Status |
| `publicationTitle` | Publication Title |
| `publicationDate` | Publication Date |
| `fiscalYear` | Fiscal Year |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/german-company-register-and-annual-accounts-lookup.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
