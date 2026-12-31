# San Francisco Building Permit Lookup Scraper: free n8n workflow

A free n8n workflow that runs the [San Francisco Building Permit Lookup Scraper](https://apify.com/crawlyth-forge/san-francisco-building-permit-lookup-scraper) Apify Actor and returns `permitNumber`, `permitTypeDefinition`, `status`, `fullAddress`, `neighborhood` and more as clean, deduped rows for Google Sheets or your next node.

- Job: San francisco building permit scraper
- Platform: San
- Workflow file: [workflows/san-francisco-building-permit-lookup-scraper.json](../workflows/san-francisco-building-permit-lookup-scraper.json) (import link: `https://scraperfinder.com/n8n/san-francisco-building-permit-lookup-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/san-francisco-building-permit-lookup-scraper/
- Actor: https://apify.com/crawlyth-forge/san-francisco-building-permit-lookup-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/san-francisco-building-permit-lookup-scraper/

## What it does

Search San Francisco's official building permit records by type, status, neighborhood, district, zip code, use, construction type, cost or date range, look up by permit number, address, or assessor block and lot, and optionally include contractor, architect and engineer contacts.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `searchQuery` | string | no |  | Free-text search across permit description, address, and other text fields (mode=search). Leave blank to browse without a text query. |
| `descriptionKeyword` | string | no |  | Case-insensitive substring match on the permit's work description. Example: `kitchen remodel`. |
| `permitNumbers` | array | no | [] | Exact SF DBI permit numbers to fetch. Example: `201903226060`. |
| `streetNumber` | string | no |  | Building street number. Example: `760`. |
| `streetName` | string | no |  | Street name, without the suffix (St/Ave/Blvd). Example: `Market`. |
| `streetSuffix` | string | no |  | Optional street suffix to narrow the address match. Example: `St`. |
| `unit` | string | no |  | Optional unit/suite number to narrow the address match. |
| `block` | string | no |  | Assessor's block number. Example: `3537`. |
| `lot` | string | no |  | Assessor's lot number. Example: `027`. |
| `permitType` | string | no |  | Filter to a single DBI permit type. |
| `status` | string | no |  | Filter to a single current permit status. |

28 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "search",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `permitNumber` | Permit Number |
| `permitTypeDefinition` | Permit Type Definition |
| `status` | Status |
| `fullAddress` | Full Address |
| `neighborhood` | Neighborhood |
| `filedDate` | Filed Date |
| `issuedDate` | Issued Date |
| `estimatedCost` | Estimated Cost |
| `description` | Description |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/san-francisco-building-permit-lookup-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
