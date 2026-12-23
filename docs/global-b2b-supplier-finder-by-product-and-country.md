# Global B2B Supplier Finder: Kompass, TradeKey & IQS: free n8n workflow

A free n8n workflow that runs the [Global B2B Supplier Finder: Kompass, TradeKey & IQS](https://apify.com/dataspryva/global-b2b-supplier-finder-by-product-and-country) Apify Actor and returns `source`, `companyName`, `phone`, `email`, `price` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Global B2B supplier
- Platform: Global
- Workflow file: [workflows/global-b2b-supplier-finder-by-product-and-country.json](../workflows/global-b2b-supplier-finder-by-product-and-country.json) (import link: `https://scraperfinder.com/n8n/global-b2b-supplier-finder-by-product-and-country.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/global-b2b-supplier-finder-by-product-and-country/
- Actor: https://apify.com/dataspryva/global-b2b-supplier-finder-by-product-and-country
- Agent skill for the same Actor: https://scraperfinder.com/skills/global-b2b-supplier-finder-by-product-and-country/

## Watch the Short

- [Find pump suppliers beyond your usual contact](https://www.youtube.com/shorts/DtERq3LcfPg)

## What it does

Find B2B suppliers, manufacturers and wholesalers on Kompass, TradeKey, IQS Directory, TradeIndia, ExportersIndia and GLEIF by product, keyword or country, with contacts, MOQ, prices, certifications and company details.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchCompanies | Choose what to do: search by keyword, browse a country/type directory, browse activity/region URLs, or fetch profile URLs. |
| `query` | string | no | pumps | Company name, product, or service keyword (mode=searchCompanies). |
| `searchType` | string | no | all | Match all text, company names only, or products/services only (mode=searchCompanies). |
| `country` | string | no | DE | Kompass market used for search and directory browsing, and to filter records to that country. |
| `companyType` | string | no | any | Filter by company role. Directory mode opens the matching country path; search mode filters card roles. |
| `sector` | string | no | any | Kompass sector used by mode=browseDirectory. Choose any to skip the sector path. |
| `directoryUrls` | array | no | [] | Activity, region, sector, producer, distributor, service, importer, or exporter URLs (mode=browseCategoryOrRegion). Paste page URLs from any Kompass country site. |
| `companyUrls` | array | no | [] | Kompass company profile URLs or bare Kompass IDs such as IT0050676 (mode=companyDetails). |
| `includeDetails` | boolean | no | true | Fetch each company profile for contacts, address, legal IDs, executives, products, and catalogues. Turn this off for cheaper card-only searches. |
| `maxItems` | integer | no | 100 | Maximum number of company records to return. Status rows do not count toward this limit. |
| `maxPages` | integer | no | 5 | Maximum live keyword-search pages to read (mode=searchCompanies). Kompass exposes about five pages per keyword. |
| `archivePages` | integer | no | 8 | Wayback CDX index pages to scan per market when live pages are blocked (mode=searchCompanies). Each page holds about 1,700 archived company URLs. |

Starter input (edit it in **Configure input**):

```json
{
  "includeDetails": false,
  "maxItems": 25,
  "maxPages": 1,
  "archivePages": 1,
  "mode": "searchCompanies"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `source` | Source |
| `companyName` | Company Name |
| `title` | Title |
| `country` | Country |
| `city` | City |
| `phone` | Phone |
| `email` | Email |
| `price` | Price |
| `productUrl` | Product Url |
| `companyUrl` | Company Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `productUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/global-b2b-supplier-finder-by-product-and-country.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
