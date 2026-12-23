# ImportYeti US Importer & Global Supplier Search: free n8n workflow

A free n8n workflow that runs the [ImportYeti US Importer & Global Supplier Search](https://apify.com/nimbryxo-studio/importyeti-us-importer-and-global-supplier-search) Apify Actor and returns `companyName`, `dataset`, `country`, `address`, `totalShipments` and more as clean, deduped rows for Google Sheets or your next node.

- Job: ImportYeti US importer
- Platform: ImportYeti
- Workflow file: [workflows/importyeti-us-importer-and-global-supplier-search.json](../workflows/importyeti-us-importer-and-global-supplier-search.json) (import link: `https://scraperfinder.com/n8n/importyeti-us-importer-and-global-supplier-search.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/importyeti-us-importer-and-global-supplier-search/
- Actor: https://apify.com/nimbryxo-studio/importyeti-us-importer-and-global-supplier-search
- Agent skill for the same Actor: https://scraperfinder.com/skills/importyeti-us-importer-and-global-supplier-search/

## Watch the Short

- [The importer profiles your shortlist misses](https://www.youtube.com/shorts/tova28w1KgU)

## What it does

Search US importers and suppliers by company, product, or HS code, or load US import, US export, and Mexico profiles with partners, lanes, carriers, HS/HTS data, contacts, and optional BOL shipment rows.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchImporters | What to do. Search by keyword, load specific company/supplier profiles, or explore an HS code. |
| `query` | string | no | electronics | Company name or product keyword for searchImporters/searchSuppliers. Optional in companyProfile (a profile URL here is used when startUrls is empty) and in searchByHsCode (a… |
| `startUrls` | array | no | [] | For companyProfile: ImportYeti profile URLs or paths. Accepts company/..., supplier/..., us-export/company/..., mx/company/..., and mx/supplier/... (e.g. |
| `hsCode` | string | no |  | For searchByHsCode: 2-10 digits. 2-digit chapters (84) and 4-digit headings (8418) load their page directly; 6+ digit subheadings use the HS search API (e.g. 841810 or 8418.10). |
| `maxItems` | integer | no | 20 | Maximum number of dataset records across companies, HS summaries, and shipment rows. |
| `includeShipments` | boolean | no | false | Add one record per recent bill of lading with recordType=shipment. US import profiles expose up to 100 recent BOLs (two 50-row views merged by BOL); US export and Mexico profiles… |
| `since` | string | no |  | Optional recency filter, YYYY-MM-DD or DD/MM/YYYY. Applies to shipment dates and to a company's most recent shipment date. Records without a date are excluded when this is set. |
| `addressContains` | string | no |  | Optional case-insensitive filter on the company or supplier address, e.g. a state, city, or street keyword. |
| `proxyConfiguration` | object | no | {"useApifyProxy":true} | Optional proxy settings. ImportYeti allows about 25 requests per IP before a login wall; Apify Proxy AUTO (included in the plan) rotates exit IPs. No residential proxy is required. |

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "searchImporters"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `companyName` | Company Name |
| `dataset` | Dataset |
| `country` | Country |
| `address` | Address |
| `totalShipments` | Total Shipments |
| `shipments12m` | Shipments12m |
| `mostRecentShipment` | Most Recent Shipment |
| `bol` | Bol |
| `date` | Date |
| `counterpartyName` | Counterparty Name |
| `hsCode` | Hs Code |
| `companyUrl` | Company Url |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/importyeti-us-importer-and-global-supplier-search.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
