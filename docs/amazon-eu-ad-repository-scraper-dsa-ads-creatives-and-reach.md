# Amazon EU Ad Repository Scraper — DSA Ads, Creatives & Reach: free n8n workflow

A free n8n workflow that runs the [Amazon EU Ad Repository Scraper — DSA Ads, Creatives & Reach](https://apify.com/xyrelith-data/amazon-ad-library) Apify Actor and returns `advertiserName`, `advertisementPurpose`, `firstShown`, `impressionsText` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Amazon EU ad repository — DSA ads, creatives scraper
- Platform: Amazon
- Workflow file: [workflows/amazon-eu-ad-repository-scraper-dsa-ads-creatives-and-reach.json](../workflows/amazon-eu-ad-repository-scraper-dsa-ads-creatives-and-reach.json) (import link: `https://scraperfinder.com/n8n/amazon-eu-ad-repository-scraper-dsa-ads-creatives-and-reach.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/amazon-eu-ad-repository-scraper-dsa-ads-creatives-and-reach/
- Actor: https://apify.com/xyrelith-data/amazon-ad-library
- Agent skill for the same Actor: https://scraperfinder.com/skills/amazon-eu-ad-repository-scraper-dsa-ads-creatives-and-reach/

## What it does

Query Amazon's EU Digital Services Act ad repository across nine storefronts: keyword or ad-id lookup, restricted-ad browse, advertiser and payer filters, per-country reach bands and creatives saved to storage.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch: keyword/browse search, exact ad-id lookup, or the restricted-ads catalogue. |
| `searchTerms` | array | no | [] | Brand, advertiser, creator, product or content words (mode=search). Empty = browse all ads in the country/date window. |
| `adIds` | array | no | [] | Amazon ad ids (hex or amzn1.*) or full ad-library detail URLs. |
| `country` | string | no | All | Only ads delivered in this country (Amazon's location filter). Use All for every EU country. |
| `marketplace` | string | no | amazon.de | EU storefront used for requests and detail links. All nine serve the same EU-wide repository; the Country field is the real filter. |
| `dateRange` | string | no | last30days | Window in which the ad was delivered. Custom uses Start/End; All includes the oldest rows Amazon serves. |
| `startDate` | string | no |  | First delivery day, YYYY-MM-DD. Only used when dateRange=custom. |
| `endDate` | string | no |  | Last delivery day, YYYY-MM-DD. Only used when dateRange=custom. |
| `restrictedAds` | string | no | exclude | Exclude restricted ads, merge them after normal results, or browse only the restricted catalogue. Amazon has no text search for restricted ads. |
| `contentType` | string | no | all | All rows, sponsored ads only, or affiliate/influencer marketing content only. |
| `advertiserNames` | array | no | [] | Keep ads whose advertiser name matches any of these (client-side; match type below). Leave empty for all. |
| `payerNames` | array | no | [] | Keep ads whose payer name matches any of these (client-side). Amazon cannot search payers. Leave empty for all. |

9 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "country": "Germany",
  "dateRange": "all",
  "mediaMode": "none",
  "maxMediaFiles": 0,
  "maxItems": 25,
  "maxPagesPerSearch": 1,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `adId` | Ad Id |
| `advertiserName` | Advertiser Name |
| `advertisementPurpose` | Advertisement Purpose |
| `firstShown` | First Shown |
| `impressionsText` | Impressions Text |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/amazon-eu-ad-repository-scraper-dsa-ads-creatives-and-reach.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
