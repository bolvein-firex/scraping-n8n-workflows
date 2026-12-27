# local.ch Business Finder by Canton & Category: free n8n workflow

A free n8n workflow that runs the [local.ch Business Finder by Canton & Category](https://apify.com/nimbryxo-studio/local-ch-business-finder-by-canton-and-category) Apify Actor and returns `name`, `category`, `phone`, `rating`, `reviewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: local.ch business
- Platform: local.ch
- Workflow file: [workflows/local-ch-business-finder-by-canton-and-category.json](../workflows/local-ch-business-finder-by-canton-and-category.json) (import link: `https://scraperfinder.com/n8n/local-ch-business-finder-by-canton-and-category.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/local-ch-business-finder-by-canton-and-category/
- Actor: https://apify.com/nimbryxo-studio/local-ch-business-finder-by-canton-and-category
- Agent skill for the same Actor: https://scraperfinder.com/skills/local-ch-business-finder-by-canton-and-category/

## What it does

Search local.ch by business category and Swiss city or canton, or fetch full business profiles by direct URL, for names, addresses, phone numbers, ratings, opening hours, coordinates and social links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch: search a category + city/canton, or fetch full business profiles from direct local.ch URLs. |
| `category` | string | no | restaurant | Business category to search for. Pick a common category, or choose 'Custom category' and type your own below (mode=search). |
| `customCategory` | string | no |  | Free-text category not in the curated list above, e.g. 'Locksmith' or 'IT services' (mode=search). Takes priority over 'Category' when set. |
| `location` | string | no | Zurich | Swiss city or town to search in, e.g. Zurich, Geneva, Lugano, Basel. Use the Canton field for a whole-canton search (mode=search). |
| `canton` | string | no |  | Search an entire Swiss canton instead of a single city. Takes priority over 'City or canton' when set (mode=search). |
| `language` | string | no | en | Language edition of local.ch to scrape from. Same underlying business data; affects category/label translations in the raw page (does not change output field names). |
| `sortBy` | string | no | relevance | How to order search results after fetching (mode=search). local.ch itself only returns relevance order, so 'rating' and 'name' are applied client-side across the fetched batch. |
| `openNowOnly` | boolean | no | false | Only return businesses that are currently open, based on local.ch's own open/closed badge (mode=search). |
| `minRating` | integer | no | 0 | Only return businesses rated at least this many stars, e.g. 4 for 4.0+ (mode=search). 0 means no minimum. |
| `fetchDetails` | boolean | no | false | For each search result, also visit its business profile page to collect email, website, social links, precise coordinates, full opening hours, and photos. |
| `businessUrls` | array | no | [] | Direct local.ch business profile URLs to fetch, e.g. `https://www.local.ch/en/d/zurich/8001/restaurant/some-business-abc123.` Use the 'sourceUrl' field from search results. |
| `maxItems` | integer | no | 20 | Hard cap on the number of business records to return. |

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `name` | Name |
| `category` | Category |
| `city` | City |
| `street` | Street |
| `phone` | Phone |
| `rating` | Rating |
| `reviewCount` | Review Count |
| `website` | Website |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/local-ch-business-finder-by-canton-and-category.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
