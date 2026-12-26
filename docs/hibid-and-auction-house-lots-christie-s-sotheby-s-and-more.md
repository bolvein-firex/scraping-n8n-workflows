# HiBid & Auction House Lots: Christie's, Sotheby's & more: free n8n workflow

A free n8n workflow that runs the [HiBid & Auction House Lots: Christie's, Sotheby's & more](https://apify.com/dataspryva/hibid-auction-lots-bids-and-auctioneer-directory) Apify Actor and returns `source`, `title`, `auctionTitle`, `auctioneerName`, `soldPrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: HiBid & auction house lots
- Platform: HiBid
- Workflow file: [workflows/hibid-and-auction-house-lots-christie-s-sotheby-s-and-more.json](../workflows/hibid-and-auction-house-lots-christie-s-sotheby-s-and-more.json) (import link: `https://scraperfinder.com/n8n/hibid-and-auction-house-lots-christie-s-sotheby-s-and-more.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/hibid-and-auction-house-lots-christie-s-sotheby-s-and-more/
- Actor: https://apify.com/dataspryva/hibid-auction-lots-bids-and-auctioneer-directory
- Agent skill for the same Actor: https://scraperfinder.com/skills/hibid-and-auction-house-lots-christie-s-sotheby-s-and-more/

## What it does

Search auction lots, bids, estimates and realized prices across HiBid, Christie's, Sotheby's, Bonhams, AuctionZip, Purple Wave, government surplus, storage units, coins and stamps, filtered by keyword, category, location, price and status.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | lots | What to fetch. Source-specific modes are listed with friendly labels; `lots` works for every source and keeps HiBid's original default behavior. |
| `source` | string | no | auto | Which auction source to scrape. Leave on Auto-detect to use pasted URLs, or keep default HiBid when nothing else is selected. |
| `startUrls` | array | no | [] | Paste auction, lot, category, search, seller or auctioneer URLs. The source is detected from each host automatically; for HiBid, lot/auction URLs are split into the right lookup… |
| `searchText` | string | no | tractor | Keyword or search phrase (shared across sources). Legacy keys searchQuery/query/keyword/keywords are mapped automatically. |
| `category` | string | no |  | Category filter. HiBid category IDs are unchanged; other source values are accepted natively (for example AuctionZip antiques, Christies jewellery, Catawiki category slugs… |
| `department` | string | no |  | Department name/slug for auction houses (Bonhams, Christie's, Heritage, Sotheby's). |
| `containsKeyword` | string | no |  | Keep only records whose title/description contains this text (Christie's, Delcampe, and client-side checks). |
| `searchMode` | string | no | simple | CoinArchives search syntax. |
| `searchFields` | string | no | 1 | iCollector search field selector. |
| `exactKeywords` | boolean | no | false | iCollector: require an exact keyword phrase. |
| `hasImageOnly` | boolean | no | false | iCollector: only return lots that have an image. |
| `language` | string | no | en | Listing language where the source supports locales (Catawiki). |

74 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "lots"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 50, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Title |
| `auctionTitle` | Auction Title |
| `auctioneerName` | Auctioneer Name |
| `currentBid` | Current Bid |
| `soldPrice` | Sold Price |
| `estimateLow` | Estimate Low |
| `status` | Status |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/hibid-and-auction-house-lots-christie-s-sotheby-s-and-more.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
