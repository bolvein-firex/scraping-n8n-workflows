# Yahoo Auctions Japan Live & Sold Auction Scraper: free n8n workflow

A free n8n workflow that runs the [Yahoo Auctions Japan Live & Sold Auction Scraper](https://apify.com/vexaloom-labs/yahoo-auctions-japan-keyword-and-category-price) Apify Actor and returns `title`, `currentPrice`, `buyItNowPrice`, `bids`, `watchCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Yahoo auctions japan live scraper
- Platform: Yahoo
- Workflow file: [workflows/yahoo-auctions-japan-keyword-and-category-price-scraper.json](../workflows/yahoo-auctions-japan-keyword-and-category-price-scraper.json) (import link: `https://scraperfinder.com/n8n/yahoo-auctions-japan-keyword-and-category-price-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/yahoo-auctions-japan-keyword-and-category-price-scraper/
- Actor: https://apify.com/vexaloom-labs/yahoo-auctions-japan-keyword-and-category-price
- Agent skill for the same Actor: https://scraperfinder.com/skills/yahoo-auctions-japan-keyword-and-category-price-scraper/

## Watch the Short

- [See Yahoo auction prices before you choose keywords](https://www.youtube.com/shorts/FZOnl38BKOc)

## What it does

Search Yahoo Auctions Japan by keyword, category, seller or item ID. Get live bids and buy-it-now prices, ended-auction final prices, condition, bid and watch counts, shipping, seller ratings and full item details — with price, condition, listing-type and prefecture filters.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | keywordSearch | What to scrape on Yahoo Auctions Japan. |
| `searchQueries` | array | no |  | One or more keywords, Japanese or English (mode=keywordSearch, soldSearch). Each keyword is searched separately until maxItems is reached. |
| `excludeKeywords` | array | no |  | Listings containing any of these words are removed (all search modes). |
| `categoryIds` | array | no |  | Yahoo Auctions category IDs, e.g. 23336 for Computers. Used by browseCategory and as an optional filter for keywordSearch/soldSearch. |
| `sellerIds` | array | no |  | Seller IDs or seller page URLs (mode=sellerListings), e.g. FCm8JEeKSC4qTg4Ww3SAS54XL2aKF. |
| `itemIds` | array | no |  | Auction IDs or item page URLs (mode=itemDetails), e.g. w1250838886 or `https://page.auctions.yahoo.co.jp/jp/auction/w1250838886.` |
| `condition` | string | no | any | Only return listings in this condition grade. |
| `listingType` | string | no | all | Auctions, fixed-price listings, or both. |
| `sortBy` | string | no | relevance | Result order. When Yahoo's JSON endpoint is unavailable, fallback pages are sorted locally within each fetched page window. |
| `minPrice` | integer | no |  | Only include listings at or above this price in yen. |
| `maxPrice` | integer | no |  | Only include listings at or below this price in yen. |
| `priceType` | string | no | currentPrice | Use the current bid price or the buy-it-now price for minPrice/maxPrice. |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "PlayStation 5"
  ],
  "maxItems": 25,
  "mode": "keywordSearch"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `itemId` | Item Id |
| `title` | Title |
| `currentPrice` | Current Price |
| `currency` | Currency |
| `buyItNowPrice` | Buy It Now Price |
| `bids` | Bids |
| `watchCount` | Watch Count |
| `condition` | Condition |
| `endDate` | End Date |
| `seller` | Seller |
| `prefecture` | Prefecture |
| `itemUrl` | Item Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/yahoo-auctions-japan-keyword-and-category-price-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
