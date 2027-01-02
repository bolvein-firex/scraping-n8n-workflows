# India Business Listings: Justdial, AskLaila, Sulekha & More: free n8n workflow

A free n8n workflow that runs the [India Business Listings: Justdial, AskLaila, Sulekha & More](https://apify.com/crawlyth-forge/justdial-business-directory-scraper) Apify Actor and returns `source`, `name`, `rating`, `reviewCount`, `phone` and more as clean, deduped rows for Google Sheets or your next node.

- Job: India business listings
- Platform: India
- Workflow file: [workflows/india-business-listings-justdial-asklaila-sulekha-and-more.json](../workflows/india-business-listings-justdial-asklaila-sulekha-and-more.json) (import link: `https://scraperfinder.com/n8n/india-business-listings-justdial-asklaila-sulekha-and-more.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/india-business-listings-justdial-asklaila-sulekha-and-more/
- Actor: https://apify.com/crawlyth-forge/justdial-business-directory-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/india-business-listings-justdial-asklaila-sulekha-and-more/

## What it does

Search Indian local business listings on Justdial, AskLaila, Sulekha, Hotfrog and Grotal by category and city. Get phone numbers, addresses, hours, ratings, reviews, photos and geo coordinates for lead generation.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect. Search finds businesses by category and city, or replays category/search URLs; Details opens profile pages from business URLs or IDs; Reviews collects reviews for… |
| `source` | string | no | justdial | Which Indian directory to scrape. Pick one directory, or `all` to query every supported directory with the same city/category inputs. |
| `cities` | array | no |  | Indian cities to search, e.g. Mumbai, Delhi, Bengaluru, Pune. Every category is searched in every city, for every selected source. (mode=search) |
| `categories` | array | no |  | Business categories or free-text searches as you would type them on the directory, e.g. Restaurants, Dentists, Packers And Movers. Used for every city and source. (mode=search) |
| `areas` | array | no |  | Optional localities within each city, e.g. Andheri West, Koramangala. Supported by Justdial and AskLaila (expands each city/category into one search per locality). (mode=search) |
| `searchUrls` | array | no |  | Optional category/search URLs from Justdial, AskLaila, Sulekha, Hotfrog or Grotal. Each URL is routed to its own source. (mode=search) |
| `businessUrls` | array | no |  | Business profile URLs from any supported directory (Justdial _BZDET/DT- links, AskLaila listing URLs, Sulekha profile URLs, Hotfrog company URLs, Grotal reviews pages). |
| `businessIds` | array | no |  | Justdial business document IDs, dotted or dashed, e.g. 022PXX22.XX22.140804130028.J6U9. (mode=details or mode=reviews) |
| `sort` | string | no | relevance | Order of results. Distance requires latitude and longitude; without coordinates the source order is kept. (mode=search) |
| `minRating` | number | no |  | Keep businesses rated at or above this value (0-5). Businesses without a rating are kept. (mode=search, or details when filtered) |
| `minReviews` | integer | no |  | Keep businesses with at least this many ratings. Businesses without a count are kept. AskLaila legacy key minReviewCount maps here in code. (mode=search, or details when filtered) |
| `openNow` | boolean | no | false | Keep only businesses Justdial marks as open at collection time. (mode=search) |

14 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "cities": [
    "Mumbai"
  ],
  "categories": [
    "Restaurants"
  ],
  "includeDetails": false,
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `name` | Name |
| `primaryCategory` | Primary Category |
| `city` | City |
| `area` | Area |
| `rating` | Rating |
| `reviewCount` | Review Count |
| `phone` | Phone |
| `profileUrl` | Profile Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/india-business-listings-justdial-asklaila-sulekha-and-more.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
