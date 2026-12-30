# Business Entity Search: 15 US State Registries & GLEIF: free n8n workflow

A free n8n workflow that runs the [Business Entity Search: 15 US State Registries & GLEIF](https://apify.com/xyrelith-data/new-york-dos-business-entity-registry-lookup) Apify Actor and returns `source`, `entityName`, `businessName`, `status`, `formationDate` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Business entity search
- Platform: Business
- Workflow file: [workflows/business-entity-search-15-us-state-registries-and-gleif.json](../workflows/business-entity-search-15-us-state-registries-and-gleif.json) (import link: `https://scraperfinder.com/n8n/business-entity-search-15-us-state-registries-and-gleif.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/business-entity-search-15-us-state-registries-and-gleif/
- Actor: https://apify.com/xyrelith-data/new-york-dos-business-entity-registry-lookup
- Agent skill for the same Actor: https://scraperfinder.com/skills/business-entity-search-15-us-state-registries-and-gleif/

## What it does

Search business entity registries across 15 US states including New York, Colorado, Massachusetts and Connecticut, plus global GLEIF LEIs. Get status, entity type, formation date, registered agent, officers, addresses and filings.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | byEntityName | What to look up. New York keeps its 12 original modes unchanged; other state sources map their native modes onto these shared intent names (see README per-source mode matrix). |
| `entityName` | string | no |  | Legal business name to search for, e.g. `AMAZON` or `GOOGLE ACCESS`. Shared by every state source's name-search mode (Colorado entity name, Hawaii query, Iowa business name… |
| `entityNameMatchType` | string | no | startsWith | How the entity name is matched. `Exact match` is applied after the search returns. |
| `idNumbers` | array | no |  | Registry ID numbers (DOS ID, entity ID, business number, filing/registry number, state record ID or GLEIF LEI). Pasted record-page URLs are accepted and extracted. |
| `assumedName` | string | no |  | Doing-business-as name to search for, e.g. `AMAZON FRESH`. |
| `assumedNameMatchType` | string | no | contains | How the assumed name is matched. |
| `assumedNameId` | string | no |  | Exact New York assumed-name (DBA) ID, e.g. `6502000`. |
| `agentName` | string | no |  | Registered agent name (New York, Colorado, Kentucky, Missouri, Rhode Island, West Virginia) or Oregon registered agent / authorized representative name. |
| `agentMatchType` | string | no | contains | How the registered agent name is matched. |
| `county` | string | no |  | New York county of the entity's service-of-process address. Active entities only. |
| `entityType` | string | no |  | Exact entity type recorded by NY DOS. Active entities only. For the broader official categories use `entityTypeCategories`. |
| `jurisdiction` | string | no |  | State, territory, province or country where the entity was originally formed. Active entities only. |

80 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "entityName": "AMAZON",
  "idNumbers": [
    "4087072"
  ],
  "county": "New York",
  "entityType": "DOMESTIC LIMITED LIABILITY COMPANY",
  "jurisdiction": "Delaware",
  "city": "BROOKLYN",
  "zipCode": "10001",
  "state": "NY",
  "entityStatus": "Active",
  "includeDetails": false,
  "maxItems": 25,
  "includeNameHistory": false,
  "includeAgentHistory": false,
  "includeOfficers": false,
  "includePrincipals": false,
  "includeAgents": false,
  "includeCountyDetails": false,
  "includeNonprofitDetails": false,
  "includeBenefitCompanyDetails": false,
  "mode": "byEntityName",
  "searchTerms": [
    "wireless earbuds"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.2:

| Field | Label |
|---|---|
| `source` | Source |
| `entityName` | Entity Name |
| `businessName` | Business Name |
| `entityType` | Entity Type |
| `status` | Status |
| `formationDate` | Formation Date |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/business-entity-search-15-us-state-registries-and-gleif.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
