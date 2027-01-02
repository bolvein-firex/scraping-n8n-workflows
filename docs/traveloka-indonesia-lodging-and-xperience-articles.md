# Traveloka & RedDoorz Hotel Rates, Reviews & Travel Guides: free n8n workflow

A free n8n workflow that runs the [Traveloka & RedDoorz Hotel Rates, Reviews & Travel Guides](https://apify.com/nimbryxo-studio/traveloka-indonesia-lodging-and-xperience-articles) Apify Actor and returns `source`, `name`, `starRating`, `userRating`, `rating` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Traveloka & RedDoorz hotel rates, reviews & travel guides
- Platform: Traveloka
- Workflow file: [workflows/traveloka-indonesia-lodging-and-xperience-articles.json](../workflows/traveloka-indonesia-lodging-and-xperience-articles.json) (import link: `https://scraperfinder.com/n8n/traveloka-indonesia-lodging-and-xperience-articles.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/traveloka-indonesia-lodging-and-xperience-articles/
- Actor: https://apify.com/nimbryxo-studio/traveloka-indonesia-lodging-and-xperience-articles
- Agent skill for the same Actor: https://scraperfinder.com/skills/traveloka-indonesia-lodging-and-xperience-articles/

## Watch the Short

- [Stop copying hostel ratings; compare listings](https://www.youtube.com/shorts/dIzPWENXIU0)

## What it does

Get Indonesian and Southeast Asian hotel listings from Traveloka, RedDoorz, tiket.com and OYO with nightly prices, ratings, facilities, coordinates and reviews, plus Traveloka Xperience travel articles with authors, dates and full text.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `searchQuery` | string | no | yogyakarta | City, area, or travel keyword (mode=search), e.g. `yogyakarta`, `bali`, `hotel bali`, `train`. |
| `citySlug` | string | no |  | Traveloka accommodation listing page to scrape (mode=browseByCity). All pages are paginated automatically up to `maxPages`. |
| `startUrls` | array | no | [] | Traveloka URLs to scrape (mode=byUrl): accommodation listing pages, explore category pages, or explore article pages. Listing pages are paginated automatically. |
| `locale` | string | no | en-id | Traveloka store locale. The locale also sets the price currency shown on listing pages (e.g. `en-sg` → SGD). |
| `exploreCategory` | string | no | activities | Traveloka Explore category to page through (mode=browseExplore). |
| `exploreSubcategory` | string | no |  | Optional Activities sub-category filter (mode=browseExplore with `exploreCategory=activities`). |
| `minRating` | integer | no |  | Only hotels with a guest score of at least this (Traveloka uses a 0–10 scale). |
| `minStarRating` | integer | no |  | Only hotels with at least this many stars. |
| `minReviewCount` | integer | no |  | Only hotels with at least this many guest reviews. |
| `minPrice` | integer | no |  | Only hotels whose listed starting price is at least this amount, in the locale's currency (see `locale`). |
| `maxPrice` | integer | no |  | Only hotels whose listed starting price is at most this amount, in the locale's currency (see `locale`). |

17 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "browseExplore",
  "maxPages": 1,
  "maxItems": 25,
  "proxyConfiguration": {
    "useApifyProxy": false
  },
  "location": "New York, NY",
  "keyword": "coffee shop",
  "maxResults": 50,
  "limit": 50
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `name` | Name |
| `title` | Title |
| `hotelCode` | Hotel Code |
| `hotelId` | Hotel Id |
| `city` | City |
| `location` | Location |
| `starRating` | Star Rating |
| `userRating` | User Rating |
| `rating` | Rating |
| `reviewScore` | Review Score |
| `numReviews` | Num Reviews |
| `guestReviewsCount` | Guest Reviews Count |
| `reviewCount` | Review Count |
| `price` | Price |
| `pricePerNight` | Price Per Night |
| `priceFrom` | Price From |
| `finalPrice` | Final Price |
| `priceCurrency` | Price Currency |
| `currency` | Currency |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `hotelId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/traveloka-indonesia-lodging-and-xperience-articles.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
