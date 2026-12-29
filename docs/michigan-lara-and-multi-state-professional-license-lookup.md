# Michigan LARA & Multi-State Professional License Lookup: free n8n workflow

A free n8n workflow that runs the [Michigan LARA & Multi-State Professional License Lookup](https://apify.com/crawlyth-forge/michigan-lara-professional-license-verification) Apify Actor and returns `source`, `licenseNumber`, `name`, `licenseStatus`, `licenseExpirationDate` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Michigan LARA
- Platform: Michigan
- Workflow file: [workflows/michigan-lara-and-multi-state-professional-license-lookup.json](../workflows/michigan-lara-and-multi-state-professional-license-lookup.json) (import link: `https://scraperfinder.com/n8n/michigan-lara-and-multi-state-professional-license-lookup.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/michigan-lara-and-multi-state-professional-license-lookup/
- Actor: https://apify.com/crawlyth-forge/michigan-lara-professional-license-verification
- Agent skill for the same Actor: https://scraperfinder.com/skills/michigan-lara-and-multi-state-professional-license-lookup/

## What it does

Verify professional and business licenses in Michigan, Illinois, Pennsylvania, New Jersey, New York, Virginia and California, plus Chicago and NYC business licenses, by name, number, type or location, with status, expiry and discipline.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | michigan | Which public licence registry to query. Defaults to Michigan LARA so existing tasks keep working unchanged. |
| `mode` | string | no | search | Lookup mode. Each source uses its own supported modes; unsupported values fall back to that source's default mode. |
| `licenseType` | string | no |  | Licence / credential type. Values cover Michigan LARA, Illinois IDFPR, California DRE, NYC DCWP and Texas TDLR; other sources use profession/occupation fields. |
| `licenseNumber` | string | no |  | Exact licence number. Used for direct lookups where the source exposes one. |
| `licenseNumbers` | array | no | [] | One or more licence numbers for bulk lookup modes (Chicago profiles, Illinois, NYC, Virginia, Texas, CSLB, Washington DOL). |
| `formerLicenseNumber` | string | no |  | Older/legacy license number on file (Michigan LARA). |
| `firstName` | string | no |  | Licensee first name where the source supports name search. |
| `middleName` | string | no |  | Licensee middle name (Pennsylvania PALS). |
| `middleInitial` | string | no |  | Licensee middle initial (Michigan LARA). |
| `lastName` | string | no |  | Licensee last name where the source supports name search. |
| `organizationName` | string | no |  | Business, organization or facility name. Also accepts legacy businessName / businessEntityName keys in code. |
| `dbaTradeName` | string | no |  | Doing-business-as or trade name on file (Michigan LARA). |

56 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "licenseType": "Registered Nurse",
  "maxItems": 25,
  "keyword": "coffee shop",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `source` | Source |
| `licenseNumber` | License Number |
| `name` | Name |
| `licenseType` | License Type |
| `licenseStatus` | License Status |
| `licenseExpirationDate` | License Expiration Date |
| `county` | County |
| `state` | State |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/michigan-lara-and-multi-state-professional-license-lookup.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
