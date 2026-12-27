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
| `mode` | string | yes | searchCompanies | What to fetch. Intent modes are searchProducts, searchSuppliers, companyDetails, productDetails, buyLeads, byCategory, byLetter, browseDirectory and browseCategoryOrRegion. |
| `source` | string | no | kompass | Which directory to query. Choose `auto` to detect the source from pasted URLs; otherwise pick one site. Missing source defaults to Kompass for saved tasks. |
| `query` | string | no | pumps | Product, company or service keyword. Legacy keys keyword, searchQuery and buyLeadsQuery are mapped here in code. |
| `searchType` | string | no | all | Kompass matching mode: all text, company names only, or products/services only. |
| `country` | string | no |  | Filter results to a country. Kompass uses its 62 country markets; TradeKey maps the code to its country IDs; other sources post-filter on ISO2 codes. |
| `companyType` | string | no | any | Filter Kompass directory/search results by company role. |
| `sector` | string | no | any | Kompass sector used by mode=browseDirectory (with source=kompass). |
| `state` | string | no | any | Filter suppliers to a US state. Used by IQS Directory and post-filtered on other sources that publish a state. |
| `category` | string | no | ball-bearings | One of 208 IQS Directory product categories (mode=byCategory, source=iqs). |
| `letter` | string | no | A | Starting letter for the IQS Directory A-Z company index (mode=byLetter, source=iqs). |
| `directoryUrls` | array | no | [] | Kompass activity, region, sector or company-type URLs (mode=browseCategoryOrRegion). |
| `companyUrls` | array | no | [] | Company profile URLs or IDs for mode=companyDetails. Accepts Kompass URLs/IDs, TradeKey company URLs, IQS profile URLs, and GLEIF LEIs/record URLs. |

10 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "country": "DE",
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
