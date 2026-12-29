# eBay Business Seller Contacts & VAT Directory: free n8n workflow

A free n8n workflow that runs the [eBay Business Seller Contacts & VAT Directory](https://apify.com/crawlyth-forge/ebay-business-seller-directory) Apify Actor and returns `sellerUsername`, `businessName`, `companyName`, `email`, `phone` and more as clean, deduped rows for Google Sheets or your next node.

- Job: eBay business seller contacts
- Platform: eBay
- Workflow file: [workflows/ebay-business-seller-contacts-and-vat-directory.json](../workflows/ebay-business-seller-contacts-and-vat-directory.json) (import link: `https://scraperfinder.com/n8n/ebay-business-seller-contacts-and-vat-directory.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/ebay-business-seller-contacts-and-vat-directory/
- Actor: https://apify.com/crawlyth-forge/ebay-business-seller-directory
- Agent skill for the same Actor: https://scraperfinder.com/skills/ebay-business-seller-contacts-and-vat-directory/

## What it does

Build deduplicated B2B lead lists from eBay UK and EU business seller disclosures: company name, registered address, phone, email, VAT number and company registration number, with feedback and store stats.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | How to find sellers: search live listings by keyword or category, look up seller usernames, read item IDs/URLs, or route a mixed list of eBay URLs. |
| `searchQueries` | array | no |  | (mode=search) Keywords to search on each selected marketplace. Every keyword is searched separately and sellers are deduplicated across them. |
| `categoryIds` | array | no |  | (mode=search) eBay category IDs to browse instead of, or together with, keywords. Paste numeric IDs such as 9355 (mobile phones) or a category URL. |
| `sellerUsernames` | array | no |  | (mode=sellers) eBay usernames or seller/store profile URLs. Each seller's feedback profile is checked, then one active listing is read for the legal contact block. |
| `itemIds` | array | no |  | (mode=items) eBay item IDs or full listing URLs. Bare IDs are read on the first selected marketplace; a listing URL is read on its own marketplace. |
| `startUrls` | array | no |  | (mode=urls) Mixed eBay listing, seller, store, search or category URLs. Each URL is routed to the matching lookup path. |
| `marketplaces` | array | no | ["ebay.co.uk"] | eBay sites to query (mode=search, sellers, items). EU and UK sites publish the business seller legal block; duplicates are kept once per marketplace. |
| `condition` | string | no | any | (mode=search) Restrict discovered listings to a condition group using eBay's own condition filter. |
| `minPrice` | number | no |  | (mode=search) Only discover listings at or above this price, in the marketplace currency. Leave empty for no minimum. |
| `maxPrice` | number | no |  | (mode=search) Only discover listings at or below this price, in the marketplace currency. Leave empty for no maximum. |
| `sortBy` | string | no | relevance | (mode=search) How eBay orders search results while discovering sellers. |
| `sellerCountries` | array | no |  | Keep only sellers whose registered business address is in these ISO country codes. Select from the list or type any code (for example GB, DE, FR, IT, ES, NL, PL, CN, US). |

10 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "sellers",
  "searchQueries": [
    "iphone 13"
  ],
  "sellerUsernames": [
    "musicmagpie"
  ],
  "includeStoreDetails": false,
  "maxSellers": 1,
  "maxListingsToScan": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxListingsToScan` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.11:

| Field | Label |
|---|---|
| `sellerUsername` | Seller Username |
| `businessName` | Business Name |
| `companyName` | Company Name |
| `city` | City |
| `postalCode` | Postal Code |
| `countryCode` | Country Code |
| `vatNumber` | Vat Number |
| `tradeRegisterNumber` | Trade Register Number |
| `email` | Email |
| `phone` | Phone |
| `matchingListingsCount` | Matching Listings Count |
| `marketplace` | Marketplace |
| `storeUrl` | Store Url |

The full dataset has 9 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/ebay-business-seller-contacts-and-vat-directory.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
