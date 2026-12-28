# Amazon Pharmacy Prescription Price & Prime Discount Lookup: free n8n workflow

A free n8n workflow that runs the [Amazon Pharmacy Prescription Price & Prime Discount Lookup](https://apify.com/crawlyth-forge/amazon-pharmacy-price-lookup) Apify Actor and returns `drugName`, `strength`, `dosageForm`, `retailPrice`, `primePrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Amazon pharmacy prescription price
- Platform: Amazon
- Workflow file: [workflows/amazon-pharmacy-prescription-price-and-prime-discount-lookup.json](../workflows/amazon-pharmacy-prescription-price-and-prime-discount-lookup.json) (import link: `https://scraperfinder.com/n8n/amazon-pharmacy-prescription-price-and-prime-discount-lookup.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/amazon-pharmacy-prescription-price-and-prime-discount-lookup/
- Actor: https://apify.com/crawlyth-forge/amazon-pharmacy-price-lookup
- Agent skill for the same Actor: https://scraperfinder.com/skills/amazon-pharmacy-prescription-price-and-prime-discount-lookup/

## What it does

Look up Amazon Pharmacy cash, Prime and average insurance prices for US prescriptions by drug name, product URL or a bulk drug/strength/quantity list. Rows include retail price, Prime discount, supply, form, strength, Rx flag and RxPass eligibility.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | How to find the medications to price. |
| `searchQueries` | array | no | ["atorvastatin"] | One or more generic or brand drug names, e.g. `atorvastatin`, `Lipitor`, `metformin ER`. Every query is searched and all matching products are priced. |
| `sortBy` | string | no | relevance | Order of the Amazon search result pages (mode=search). |
| `startUrls` | array | no | [] | Amazon Pharmacy product URLs, `pharmacy.amazon.com/dp/...` links or `amazon.com/dp/...` links (mode=byUrl). Use `asins` for bare IDs. |
| `asins` | array | no | [] | Bare Amazon ASINs such as `B0846GFL6G` (mode=byUrl). Combine with product URLs if you like. |
| `bulkDrugs` | array | no | [] | Each entry is a drug to resolve and price. Optional per-entry strength, form, quantity and days supply narrow the matching options. |
| `strength` | string | no |  | Only keep options whose strength contains this text, e.g. `80 MG`. Leave empty for all strengths. |
| `dosageForm` | string | no | any | Only keep options in this dosage form. Leave on Any for all forms. |
| `daysSupply` | integer | no |  | Only keep options for exactly this many days of supply, e.g. `30` or `90`. Leave empty for all supply lengths. |
| `dailyDose` | string | no | any | Only keep options for this many units per day. |
| `quantity` | integer | no |  | Only keep options with exactly this many units. Leave empty for all quantities. |
| `drugType` | string | no | any | Keep only generic products, only brand products, or both. |

4 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "includeRxPass": false,
  "maxSearchPages": 1,
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.6:

| Field | Label |
|---|---|
| `drugName` | Drug Name |
| `strength` | Strength |
| `dosageForm` | Dosage Form |
| `quantityLabel` | Quantity Label |
| `retailPrice` | Retail Price |
| `primePrice` | Prime Price |
| `primeDiscountPercent` | Prime Discount Percent |
| `rxPassEligible` | Rx Pass Eligible |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/amazon-pharmacy-prescription-price-and-prime-discount-lookup.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
