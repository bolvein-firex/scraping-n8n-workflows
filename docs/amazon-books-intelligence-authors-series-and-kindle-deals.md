# Amazon Books, Audible, AbeBooks & More Book Price Data: free n8n workflow

A free n8n workflow that runs the [Amazon Books, Audible, AbeBooks & More Book Price Data](https://apify.com/xyrelith-data/amazon-books-scraper) Apify Actor and returns `source`, `title`, `price`, `rating`, `reviewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Amazon books, audible, AbeBooks
- Platform: Amazon
- Workflow file: [workflows/amazon-books-intelligence-authors-series-and-kindle-deals.json](../workflows/amazon-books-intelligence-authors-series-and-kindle-deals.json) (import link: `https://scraperfinder.com/n8n/amazon-books-intelligence-authors-series-and-kindle-deals.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/amazon-books-intelligence-authors-series-and-kindle-deals/
- Actor: https://apify.com/xyrelith-data/amazon-books-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/amazon-books-intelligence-authors-series-and-kindle-deals/

## Watch the Short

- [Check competing book prices in one sheet](https://www.youtube.com/shorts/C_0mHUTCklU)

## What it does

Compare book data across Amazon, Audible, Barnes & Noble, AbeBooks, ThriftBooks, BookFinder, Bookshop.org, Blackwell's and more. Get prices, formats, ISBNs, conditions, sellers, series order, narrators, ratings and ebook deals from BookBub and Freebooksy.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect. Sources support the intent modes relevant to them; legacy source mode names are also accepted in code. |
| `source` | string | no | auto | Which retailer, catalog or deals source to use. `auto` detects the source from pasted URLs and otherwise uses Amazon. |
| `searchQueries` | array | no | [] | One or more keyword queries. Used by Amazon search and any source in search mode. |
| `searchQuery` | string | no |  | Single keyword query (Audible, Barnes & Noble, AbeBooks, Bookshop, BookWalker, Open Library and others). |
| `query` | string | no |  | Legacy single-query field mapped onto searchQuery/searchQueries. |
| `asins` | array | no | [] | Amazon ASINs (details, series) or Audible ASINs. |
| `isbns` | array | no | [] | ISBN-10 or ISBN-13 values for ISBN lookups and price comparisons. |
| `isbn` | string | no |  | Single ISBN mapped onto isbns. |
| `bookUrls` | array | no | [] | Full product, listing or series URLs. The source is auto-detected from the host when source=auto. |
| `listingUrls` | array | no | [] | Legacy AbeBooks listing URLs mapped onto bookUrls/startUrls. |
| `startUrls` | array | no | [] | Full source URLs for detail/URL modes. |
| `bookUrl` | string | no |  | Single book URL mapped onto startUrls/bookUrls. |

96 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "harry potter"
  ],
  "sinceDate": "2027-01-15",
  "maxItems": 25,
  "maxPages": 1,
  "mode": "search",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.9:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Title |
| `authors` | Authors |
| `isbn` | ISBN |
| `asin` | ASIN |
| `format` | Format |
| `condition` | Condition |
| `price` | Price |
| `currency` | Currency |
| `rating` | Rating |
| `reviewCount` | Reviews |
| `sellerName` | Seller |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `asin` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/amazon-books-intelligence-authors-series-and-kindle-deals.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
