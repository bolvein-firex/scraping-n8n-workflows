# Kleinanzeigen Classifieds Listing & Attribute Scraper: free n8n workflow

A free n8n workflow that runs the [Kleinanzeigen Classifieds Listing & Attribute Scraper](https://apify.com/crawlyth-forge/kleinanzeigen-classifieds-listing-and-attribute) Apify Actor and returns `title`, `price`, `priceCurrency`, `postalCode`, `city` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Kleinanzeigen classifieds listing scraper
- Platform: Kleinanzeigen
- Workflow file: [workflows/kleinanzeigen-classifieds-listing-and-attribute-scraper.json](../workflows/kleinanzeigen-classifieds-listing-and-attribute-scraper.json) (import link: `https://scraperfinder.com/n8n/kleinanzeigen-classifieds-listing-and-attribute-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/kleinanzeigen-classifieds-listing-and-attribute-scraper/
- Actor: https://apify.com/crawlyth-forge/kleinanzeigen-classifieds-listing-and-attribute
- Agent skill for the same Actor: https://scraperfinder.com/skills/kleinanzeigen-classifieds-listing-and-attribute-scraper/

## What it does

Scrape Kleinanzeigen.de classified ads by keyword, category, location or search URL. Returns price, price type, location, category, seller, dates, images, shipping and category-specific attributes. HTTP-only and cookieless.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `searchUrls` | array | no |  | Kleinanzeigen search-result URLs. Paste any search, category or filtered search from the site. The actor adds its own filters and walks the pages. |
| `searchKeywords` | string | no |  | Search Kleinanzeigen by keyword, for example "BMW E61" or "iPhone 15 Pro". Combine with category, location and the filters below. |
| `category` | string | no |  | Restrict a keyword search to one top-level Kleinanzeigen category. |
| `location` | string | no |  | City, district or German postal code for a keyword search, for example "Berlin" or "10115". |
| `radiusKm` | string | no | 0 | Search radius around the location. Only used when a location is set. |
| `listingUrls` | array | no |  | Full Kleinanzeigen ad URLs to fetch individually without a search. Expired or removed ads are skipped. |
| `minPrice` | integer | no |  | Only return listings at or above this price. Applied on Kleinanzeigen and again on the returned records. |
| `maxPrice` | integer | no |  | Only return listings at or below this price. |
| `sellerType` | string | no |  | Show only private sellers, only commercial sellers, or both. |
| `adType` | string | no |  | Show only sale offers, only wanted ads, or both. |
| `sortBy` | string | no |  | Order used by Kleinanzeigen for the search results. |
| `shipping` | string | no |  | Show only ads that can be shipped, only local pickup, or both. |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchUrls": [
    "https://www.kleinanzeigen.de/s-autos/k0c216"
  ],
  "maxItems": 25,
  "maxPages": 1,
  "scrapeDetails": false,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `listingId` | ID |
| `title` | Title |
| `price` | Price |
| `priceCurrency` | Currency |
| `priceType` | Price type |
| `postalCode` | Postal code |
| `city` | City |
| `region` | Region |
| `category` | Category |
| `sellerName` | Seller |
| `sellerType` | Seller type |
| `datePostedISO` | Posted |
| `imageCount` | Images |
| `shippingAvailable` | Shipping |
| `listingUrl` | Listing URL |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `listingUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/kleinanzeigen-classifieds-listing-and-attribute-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
