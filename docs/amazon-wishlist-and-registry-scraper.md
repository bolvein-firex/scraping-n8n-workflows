# Amazon Wishlist & Registry Scraper: free n8n workflow

A free n8n workflow that runs the [Amazon Wishlist & Registry Scraper](https://apify.com/dataspryva/amazon-wishlist-and-registry-scraper) Apify Actor and returns `title`, `accessClassification`, `asin`, `price`, `rating` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Amazon wishlist scraper
- Platform: Amazon
- Workflow file: [workflows/amazon-wishlist-and-registry-scraper.json](../workflows/amazon-wishlist-and-registry-scraper.json) (import link: `https://scraperfinder.com/n8n/amazon-wishlist-and-registry-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/amazon-wishlist-and-registry-scraper/
- Actor: https://apify.com/dataspryva/amazon-wishlist-and-registry-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/amazon-wishlist-and-registry-scraper/

## Watch the Short

- [Compare public registry prices in one sheet](https://www.youtube.com/shorts/iUm8vtUsx-4)

## What it does

Scrape public/shareable Amazon wishlists, gift lists, baby registries, and wedding registries from URLs or bare wishlist IDs. Get list metadata, event dates, item ASINs, prices, quantities needed/purchased, priority, ratings, and comments.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `listUrls` | array | no |  | Direct, public/shareable Amazon list URLs. Accepted shapes: `/hz/wishlist/ls/`, the mobile `/gp/aw/ls?lid=`, `/gp/registry/wishlist/`, `/baby-reg//`, `/wedding/guest-view/` (or… |
| `listIds` | array | no |  | Bare wishlist IDs copied from a list URL (for example `2PBHI0DGWAAAF` from `/hz/wishlist/ls/2PBHI0DGWAAAF`). Each ID is opened on the marketplace selected below. |
| `marketplace` | string | no | amazon.com | Amazon marketplace used to build URLs from `listIds`. Ignored for `listUrls` because each URL already carries its own marketplace. |
| `maxItems` | integer | no | 100 | Hard cap on the number of list items scraped per list URL. The full list is followed through Amazon's own pagination until this cap is reached or the list ends. |
| `sortBy` | string | no |  | Sort order for wishlist items, matching the sort control shown on the live wishlist page. Registry pages expose their own fixed sort set; unsupported values fall back to the… |
| `proxyConfiguration` | object | no | {"useApifyProxy":true} | Apify proxy used to fetch list pages. Defaults to the free AUTO (datacenter) group; the actor escalates to a residential session automatically only if a block is detected. |

Starter input (edit it in **Configure input**):

```json
{
  "listUrls": [
    "https://www.amazon.com/hz/wishlist/ls/2PBHI0DGWAAAF"
  ],
  "maxItems": 20
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `title` | Title |
| `accessClassification` | Access Classification |
| `asin` | Asin |
| `price` | Price |
| `requestedQuantity` | Requested Quantity |
| `purchasedQuantity` | Purchased Quantity |
| `eventDate` | Event Date |
| `description` | Description |
| `rating` | Rating |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `asin` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/amazon-wishlist-and-registry-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
