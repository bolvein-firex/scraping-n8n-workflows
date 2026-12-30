# Zillow For-Sale, Rent & Sold Listing Extractor: free n8n workflow

A free n8n workflow that runs the [Zillow For-Sale, Rent & Sold Listing Extractor](https://apify.com/nimbryxo-studio/zillow-for-sale-rent-and-sold-listing-extractor) Apify Actor and returns `source`, `address`, `price`, `soldPrice`, `beds` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Zillow for-sale, rental and sold listings
- Platform: Zillow
- Workflow file: [workflows/zillow-for-sale-rent-and-sold-listing-extractor.json](../workflows/zillow-for-sale-rent-and-sold-listing-extractor.json) (import link: `https://scraperfinder.com/n8n/zillow-for-sale-rent-and-sold-listing-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/zillow-for-sale-rent-and-sold-listing-extractor/
- Actor: https://apify.com/nimbryxo-studio/zillow-for-sale-rent-and-sold-listing-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/zillow-for-sale-rent-and-sold-listing-extractor/
- Complete use case on the same Actor: [Find Zillow rental deals across your markets with cash-on-cash underwriting, Apify, Google Sheets and Gmail](../use-cases/zillow-for-sale-rent-and-sold-listing-extractor.json). Underwrites new Zillow listings in your markets with your financing (cash-on-cash, cap rate, cash flow) and emails the ranked deals and price cuts that clear your bar.
- Step-by-step tutorial: [Zillow for-sale, rental and sold listings with n8n (free workflow)](https://dev.to/scraperfinder/zillow-for-sale-rental-and-sold-listings-with-n8n-free-workflow-2oa9)

## Watch the Short

- [The Listing Was Gone Before The Portal Email](https://www.youtube.com/shorts/bNjKOMdRlSY)

## What it does

Search Zillow by city, ZIP, URL, ZPID or address for active, rental or sold listings. Filter by price, beds, baths, size, type, days and amenities; enrich homes and buildings with tax, MLS, open-house, floor-plan and school data.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | BUY | Search active for-sale listings, rentals, or recently sold listings. |
| `search` | string | no |  | City, ZIP, neighborhood, county or state to search (for example 'Houston, TX' or '77002'). |
| `maxItems` | integer | no | 50 | Maximum number of records for the whole run across all sources (1-5000). |
| `endPage` | integer | no | 5 | Maximum search result pages per search task (1-24). Zillow returns up to 41 listings per page. |
| `startUrls` | array | no | [] | Property detail URLs, /apartments/ building URLs, or Zillow search page URLs. Search URLs keep their own filters and mode. |
| `zpids` | array | no |  | Zillow property IDs or URLs containing _zpid. Each ZPID is resolved to its canonical detail page. |
| `addresses` | array | no |  | Full street addresses to resolve to Zillow property pages, for example '1306 Castle Ct, Houston, TX 77006'. |
| `priceMin` | integer | no |  | Minimum listing price in US dollars. |
| `priceMax` | integer | no |  | Maximum listing price in US dollars. |
| `bedsMin` | string | no | any | Minimum number of bedrooms. |
| `bathsMin` | string | no | any | Minimum number of bathrooms. |
| `sqftMin` | integer | no |  | Minimum living area in square feet. |

21 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "BUY",
  "search": "Austin, TX",
  "maxItems": 25,
  "scrapeDetails": true,
  "daysOnZillow": "7",
  "sortBy": "newest"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `address` | Address |
| `price` | Price |
| `soldPrice` | Sold Price |
| `beds` | Beds |
| `baths` | Baths |
| `sqft` | Sqft |
| `propertyType` | Type |
| `status` | Status |
| `daysOnZillow` | Days |
| `url` | URL |

The full dataset has 227 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/zillow-for-sale-rent-and-sold-listing-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
