# Yelp Business Reviews & Food Truck Vendor Directory: free n8n workflow

A free n8n workflow that runs the [Yelp Business Reviews & Food Truck Vendor Directory](https://apify.com/nimbryxo-studio/yelp-business-search-and-review-scraper) Apify Actor and returns `source`, `name`, `rating`, `reviewCount`, `price` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Yelp business reviews
- Platform: Yelp
- Workflow file: [workflows/yelp-business-search-and-review-scraper.json](../workflows/yelp-business-search-and-review-scraper.json) (import link: `https://scraperfinder.com/n8n/yelp-business-search-and-review-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/yelp-business-search-and-review-scraper/
- Actor: https://apify.com/nimbryxo-studio/yelp-business-search-and-review-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/yelp-business-search-and-review-scraper/

## Watch the Short

- [Put restaurant reviews in one sheet](https://www.youtube.com/shorts/5-c0S5bTA0I)

## What it does

Scrape Yelp business profiles and full review histories plus Roaming Hunger food trucks, caterers and OpenStreetMap local food businesses: ratings, hours, contacts, photos, menus and booking details.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search Yelp by keyword and location, or look up specific business URLs, aliases, or 22-character business IDs. |
| `searchQuery` | string | no | pizza | Keyword to search for in mode=search, for example 'pizza', 'plumber', or 'coffee shop'. |
| `location` | string | no | New York, NY | City, neighborhood, or ZIP code to search in mode=search, for example 'New York, NY' or '10012'. |
| `startUrls` | array | no | [] | In mode=search, paste Yelp search URLs. In mode=direct, paste business URLs, aliases, or 22-character business IDs. |
| `categories` | array | no | [] | Optional Yelp category aliases or names used to narrow search results, for example 'pizza', 'coffee', or 'home_services'. They are combined with the search query. |
| `sortBy` | string | no | recommended | Ordering for mode=search result pages. |
| `price` | array | no | [] | Optional price levels for mode=search. Leave empty for every price level. |
| `minRating` | number | no | 0 | Drop businesses rated below this value. Set to 0 to keep every rating. |
| `maxItems` | integer | no | 50 | Hard cap on business records in the dataset. Search is limited to Yelp's 240-result ceiling per query. |
| `maxReviewsPerBusiness` | integer | no | 20 | Maximum reviews collected for each business. Reviews are paged 49 at a time from Yelp's public review feed. |
| `includeReviews` | boolean | no | true | Turn off to collect only business profiles and skip the review feed. |
| `reviewSort` | string | no | DATE_DESC | Ordering applied to each business's review feed. |

3 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "direct",
  "startUrls": [
    "https://www.yelp.com/biz/prince-street-pizza-new-york-2"
  ],
  "maxItems": 25,
  "maxReviewsPerBusiness": 5
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.2:

| Field | Label |
|---|---|
| `source` | Source |
| `name` | Name |
| `rating` | Rating |
| `reviewCount` | Reviews |
| `price` | Price |
| `phone` | Phone |
| `city` | City |
| `state` | State |
| `categories` | Categories |
| `url` | Yelp URL |
| `searchRank` | Search rank |
| `sponsored` | Sponsored |

The full dataset has 70 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/yelp-business-search-and-review-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
