# Yelp Business Profile, Hours & Menu Extractor: free n8n workflow

A free n8n workflow that runs the [Yelp Business Profile, Hours & Menu Extractor](https://apify.com/dataspryva/yelp-business-profile-hours-and-menu-extractor) Apify Actor and returns `name`, `aggregatedRating`, `reviewCount`, `priceRange`, `phone` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Yelp business profile, hours scraper
- Platform: Yelp
- Workflow file: [workflows/yelp-business-profile-hours-and-menu-extractor.json](../workflows/yelp-business-profile-hours-and-menu-extractor.json) (import link: `https://scraperfinder.com/n8n/yelp-business-profile-hours-and-menu-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/yelp-business-profile-hours-and-menu-extractor/
- Actor: https://apify.com/dataspryva/yelp-business-profile-hours-and-menu-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/yelp-business-profile-hours-and-menu-extractor/

## Watch the Short

- [Stop building restaurant lists one tab at a time](https://www.youtube.com/shorts/DgvlRzMA0Bo)

## What it does

Collect Yelp business profiles, weekly opening hours, full menus with prices, photo galleries, owner replies, contact details, and reviews by keyword search or direct business URL.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search Yelp by keyword and location, or look up specific business URLs, aliases, or 22-character business IDs. |
| `searchQueries` | array | no | [] | Keywords to search for in mode=search, for example 'pizza', 'plumber', or 'coffee shop'. Each query is combined with each location. |
| `locations` | array | no | [] | Cities, neighborhoods, or ZIP codes to search in mode=search, for example 'New York, NY' or '10012'. |
| `startUrls` | array | no | [] | In mode=search, paste Yelp search URLs. In mode=direct, paste business URLs, aliases, or 22-character business IDs. |
| `categories` | array | no | [] | Optional Yelp category aliases or names used to narrow search results, for example 'pizza', 'coffee', or 'home_services'. |
| `sortBy` | string | no | recommended | Ordering for mode=search result pages. |
| `price` | array | no | [] | Optional price levels for mode=search. Leave empty for every price level. |
| `minRating` | number | no | 0 | Drop businesses rated below this value. Set to 0 to keep every rating. |
| `maxItems` | integer | no | 50 | Hard cap on business records in the dataset. Search is limited to Yelp's 240-result ceiling per query. |
| `includeReviews` | boolean | no | true | Turn off to collect only business profiles, hours, and menus and skip the review feed. |
| `maxReviewsPerBusiness` | integer | no | 20 | Maximum reviews collected for each business. Reviews are paged 49 at a time from Yelp's public review feed. |
| `reviewSort` | string | no | DATE_DESC | Ordering applied to each business's review feed. |

6 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "direct",
  "startUrls": [
    "https://www.yelp.com/biz/prince-street-pizza-new-york-2"
  ],
  "maxItems": 25,
  "maxReviewsPerBusiness": 3,
  "maxPhotos": 20
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `name` | Name |
| `aggregatedRating` | Rating |
| `reviewCount` | Reviews |
| `priceRange` | Price |
| `phone` | Phone |
| `claimStatus` | Claim Status |
| `menu` | Menu |

The full dataset has 18 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/yelp-business-profile-hours-and-menu-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
