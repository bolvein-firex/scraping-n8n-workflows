# Goldin Auction Lots, Sold Comps & Grader Intelligence: free n8n workflow

A free n8n workflow that runs the [Goldin Auction Lots, Sold Comps & Grader Intelligence](https://apify.com/crawlyth-forge/goldin-auctions-scraper) Apify Actor and returns `title`, `status`, `currentPrice`, `finalPrice`, `grader` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Goldin auction lots, sold comps
- Platform: Goldin
- Workflow file: [workflows/goldin-auction-lots-sold-comps-and-grader-intelligence.json](../workflows/goldin-auction-lots-sold-comps-and-grader-intelligence.json) (import link: `https://scraperfinder.com/n8n/goldin-auction-lots-sold-comps-and-grader-intelligence.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/goldin-auction-lots-sold-comps-and-grader-intelligence/
- Actor: https://apify.com/crawlyth-forge/goldin-auctions-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/goldin-auction-lots-sold-comps-and-grader-intelligence/

## What it does

Track Goldin collectibles auctions, live lots and sold prices. Filter by category, grader, grade, auction, status, price and year; get hammer prices, buyer premium, bids, images and lot URLs.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | lots | What to collect. Lots searches live/upcoming inventory; Sold prices searches the historical comps archive; Auctions lists auction events; By URLs resolves individual Goldin lot… |
| `searchQuery` | string | no |  | Player, set, card, team or grader words to search for. Leave empty to browse all matching lots. Used by mode=lots and mode=soldPrices. In mode=auctions it filters auction titles. |
| `lotUrls` | array | no |  | Goldin item links (goldin.co/item/...), legacy /auctions/ links, or bare meta slugs. Used by mode=byUrls. |
| `auctionId` | string | no |  | Restrict lots to one Goldin auction ID (mode=lots or mode=soldPrices). |
| `status` | string | no | live | Lot status. In mode=lots: live, upcoming or all (sold is accepted and switches to the sold archive). In mode=soldPrices it is always sold. |
| `auctionType` | string | no | all | Goldin sale format. |
| `category` | string | no | all | Goldin category filter. `all` leaves it open. |
| `subCategory` | string | no | all | Goldin sub-category such as Basketball, Pokemon or Watches. `all` leaves it open. |
| `itemType` | string | no | all | Kind of collectible. |
| `grader` | string | no | all | Certification / grading company filter. `all` leaves it open. |
| `minGrade` | number | no |  | Lowest numeric grade to keep (1-10). Lots without a numeric grade are excluded when this is set. |
| `maxGrade` | number | no |  | Highest numeric grade to keep (1-10). Lots without a numeric grade are excluded when this is set. |

11 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "Michael Jordan",
  "maxItems": 25,
  "includeDetails": false,
  "includeLotCounts": false,
  "mode": "lots"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.4:

| Field | Label |
|---|---|
| `title` | Title |
| `status` | Status |
| `currentPrice` | Current Price |
| `finalPrice` | Final Price |
| `grader` | Grader |
| `grade` | Grade |
| `auctionType` | Auction Type |
| `endTime` | End Time |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/goldin-auction-lots-sold-comps-and-grader-intelligence.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
