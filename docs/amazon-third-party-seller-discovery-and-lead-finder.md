# Amazon Third-Party Seller Discovery & Lead Finder: free n8n workflow

A free n8n workflow that runs the [Amazon Third-Party Seller Discovery & Lead Finder](https://apify.com/xyrelith-data/amazon-seller-discovery-leads) Apify Actor and returns `sellerName`, `marketplace`, `businessName`, `positiveRatingPercent`, `ratingCountLifetime` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Amazon Third-Party seller discovery
- Platform: Amazon
- Workflow file: [workflows/amazon-third-party-seller-discovery-and-lead-finder.json](../workflows/amazon-third-party-seller-discovery-and-lead-finder.json) (import link: `https://scraperfinder.com/n8n/amazon-third-party-seller-discovery-and-lead-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/amazon-third-party-seller-discovery-and-lead-finder/
- Actor: https://apify.com/xyrelith-data/amazon-seller-discovery-leads
- Agent skill for the same Actor: https://scraperfinder.com/skills/amazon-third-party-seller-discovery-and-lead-finder/

## What it does

Find third-party Amazon sellers behind keywords, categories, best-seller lists, brands or ASINs. Each seller row carries the published business name, address, country, VAT/registration, phone and email where shown, ratings over 30 days to lifetime, offer and FBA context, and optional buyer feedback.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | keyword | How seller leads are discovered. Keyword search, category page, best-seller list, brand search or a list of ASINs. |
| `keywords` | array | no | [] | Product keywords to search on each selected marketplace. Each search is paged until the product limit is reached, then the offers behind every product are read and their sellers… |
| `categoryUrls` | array | no | [] | Amazon category pages or browse nodes, for example `https://www.amazon.com/b?node=172282,` `https://www.amazon.com/s?rh=n%3A172282` or just 172282. A URL keeps its own marketplace. |
| `bestSellerUrls` | array | no | [] | Amazon Best Sellers pages, for example `https://www.amazon.com/gp/bestsellers/electronics/` or an /zgbs/ path. The page's top-100 product ranking is read without a browser. |
| `brands` | array | no | [] | Brand names to search for, or Amazon brand-store URLs. A bare brand runs on every selected marketplace. |
| `asins` | array | no | [] | Product ASINs or product URLs whose every visible offer should be scanned. A URL keeps its own marketplace; a bare ASIN runs on the selected marketplaces. |
| `marketplaces` | array | no | ["amazon.com"] | Amazon stores to scan. Bare keywords, brands and ASINs run on every selected store; a pasted URL uses the store in the URL. |
| `maxProducts` | integer | no | 10 | How many product listings to inspect for each keyword, category, best-seller list, brand or ASIN input. Each product's offer list yields the sellers behind it. |
| `maxSellers` | integer | no | 50 | Hard cap on unique seller rows emitted across the whole run, after filters. The actor keeps reading products until this many sellers pass or the inputs are exhausted. |
| `maxOfferPages` | integer | no | 2 | How many pages of a product's All Offers Display to read. Each page holds up to 10 offers with their seller IDs. Two pages cover the featured offer plus 19 more. |
| `includeAllOffers` | boolean | no | false | When on, each product's offer list is paged until Amazon's own reported offer count is reached, instead of stopping at the offer-page limit. |
| `businessCountries` | array | no | [] | Keep only sellers whose published business address ends in one of these two-letter country codes, for example DE, GB or US. Leave empty to keep every country. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "keywords": [
    "wireless charger"
  ],
  "maxProducts": 25,
  "maxSellers": 1,
  "maxOfferPages": 1,
  "maxFeedbackPerSeller": 0
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxProducts` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.18:

| Field | Label |
|---|---|
| `sellerName` | Seller |
| `sellerId` | Seller ID |
| `marketplace` | Marketplace |
| `businessName` | Business name |
| `businessCountry` | Country |
| `positiveRatingPercent` | Positive % |
| `ratingCountLifetime` | Lifetime count |
| `offerCount` | Offers |
| `fbaSharePercent` | FBA % |

The full dataset has 14 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/amazon-third-party-seller-discovery-and-lead-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
