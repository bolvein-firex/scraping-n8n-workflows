# Amazon Brand Store Page & Merchandising Crawler: free n8n workflow

A free n8n workflow that runs the [Amazon Brand Store Page & Merchandising Crawler](https://apify.com/dataspryva/amazon-brand-store-page-and-merchandising-crawler) Apify Actor and returns `brand`, `pageName`, `asin`, `title`, `url` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Amazon brand store page scraper
- Platform: Amazon
- Workflow file: [workflows/amazon-brand-store-page-and-merchandising-crawler.json](../workflows/amazon-brand-store-page-and-merchandising-crawler.json) (import link: `https://scraperfinder.com/n8n/amazon-brand-store-page-and-merchandising-crawler.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/amazon-brand-store-page-and-merchandising-crawler/
- Actor: https://apify.com/dataspryva/amazon-brand-store-page-and-merchandising-crawler
- Agent skill for the same Actor: https://scraperfinder.com/skills/amazon-brand-store-page-and-merchandising-crawler/

## Watch the Short

- [See every SKU's place in the Brand Store](https://www.youtube.com/shorts/aWrQO_A4nck)

## What it does

Crawl an Amazon Brand Store's pages, navigation, merchandising sections (images, video, headings, CTAs), every product link, and every on-page link. Resolves a brand's Store URL automatically from a product page or ASIN.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `storeUrls` | array | no | [] | Amazon Brand Store URLs, e.g. `https://www.amazon.com/stores/soundcore/page/AD6AD8C0-90C7-4C65-8000-0AC741FA2633`. At least one of storeUrls / productUrls / asins is required. |
| `productUrls` | array | no | [] | Amazon product (/dp/{ASIN}) URLs. The actor visits each product page, finds its "Visit the {Brand} Store" link, and crawls that store instead. |
| `asins` | array | no | [] | Product ASINs on amazon.com. Same resolution behavior as productUrls. |
| `crawlSubpages` | boolean | no | true | Follow the store's navigation menu (HOME, FEATURED DEALS, SSD, ...) and crawl every linked subpage, not just the landing page. |
| `maxDepth` | integer | no | 1 | How many navigation-link hops to follow from the landing page when crawlSubpages is enabled (1 = landing page's direct subpages only). |
| `maxPages` | integer | no | 10 | Hard cap on the total number of store pages (landing + subpages) fetched per store. |
| `maxProducts` | integer | no | 200 | Hard cap on the number of distinct product (ASIN) records emitted per store. |
| `includeSections` | boolean | no | true | Emit a `section` record for every merchandising module on each crawled page: its type, ID, position, heading, body copy, CTA, primary image/video, and product/link counts. |
| `includeLinks` | boolean | no | true | Emit a typed `link` record for every unique target on each crawled page (navigation, store page, product, search, external), with its section context. |
| `proxyConfiguration` | object | no | {"useApifyProxy":true} | Apify proxy. AUTO (datacenter) is used by default with homepage-priming; the actor escalates to RESIDENTIAL automatically only if it keeps getting blocked. |

Starter input (edit it in **Configure input**):

```json
{
  "storeUrls": [
    "https://www.amazon.com/stores/soundcore/page/AD6AD8C0-90C7-4C65-8000-0AC741FA2633"
  ],
  "crawlSubpages": false,
  "maxPages": 3,
  "maxProducts": 30
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxProducts` = 30, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `brand` | Brand |
| `pageName` | Page Name |
| `asin` | Asin |
| `title` | Title |
| `url` | Url |
| `storeUrl` | Store Url |
| `sectionType` | Section Type |
| `sectionId` | Section Id |
| `linkType` | Link Type |
| `sectionPosition` | Section Position |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `asin` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/amazon-brand-store-page-and-merchandising-crawler.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
