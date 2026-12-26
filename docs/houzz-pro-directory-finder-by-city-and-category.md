# Houzz & Home Service Pro Directory: Reviews and Contacts: free n8n workflow

A free n8n workflow that runs the [Houzz & Home Service Pro Directory: Reviews and Contacts](https://apify.com/dataspryva/houzz-pro-directory-finder-by-city-and-category) Apify Actor and returns `source`, `companyName`, `ratingValue`, `reviewCount`, `phoneNumber` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Houzz & home service pro directory
- Platform: Houzz
- Workflow file: [workflows/houzz-pro-directory-finder-by-city-and-category.json](../workflows/houzz-pro-directory-finder-by-city-and-category.json) (import link: `https://scraperfinder.com/n8n/houzz-pro-directory-finder-by-city-and-category.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/houzz-pro-directory-finder-by-city-and-category/
- Actor: https://apify.com/dataspryva/houzz-pro-directory-finder-by-city-and-category
- Agent skill for the same Actor: https://scraperfinder.com/skills/houzz-pro-directory-finder-by-city-and-category/

## What it does

Find contractors and home service pros on Houzz, HomeGuide, Bark, GuildQuality, Expertise.com and Snupit by city and category, with contacts, ratings and reviews, plus movers with USDOT licences, solar costs, dumpster pricing and pest control firms.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no |  | Which directory or data source to query. `houzz` is the default; selecting another source uses that source's default mode unless you also pick one of its modes. |
| `mode` | string | no |  | What to fetch. Every mode name identifies its source; legacy bare mode names (for example `search`, `byCity`, `browse`) are auto-mapped in code. |
| `country` | string | no | us | Market country code for Houzz and Bark (e.g. `us`, `uk`, `gb`, `de`). PestWorld countries use the PestWorld country field below. |
| `city` | string | no |  | City name or `City, ST` used by the selected source (Houzz search, HomeGuide location, MoveBuddha/Great Guys city, Snupit search, etc.). |
| `state` | string | no |  | US state code used by state-aware sources. Full names and slugs from legacy inputs are normalised automatically. |
| `keyword` | string | no |  | Text filter for the selected source: Houzz keyword/photo term, Bark service-name filter, GuildQuality company-name filter, or Budget Dumpster keyword. |
| `maxItems` | integer | no | 25 | Hard cap on emitted records. |
| `maxPages` | integer | no | 0 | Optional page cap for paginated sources. `0` uses the source's own ceiling. |
| `minRating` | number | no | 0 | Drop records below this rating (0–5). Sources with no rating omit the field; `0` keeps everything. |
| `minReviewCount` | integer | no | 0 | Drop records with fewer reviews. `0` keeps everything. |
| `minRecommendPercentage` | number | no | 0 | GuildQuality only: drop contractors whose customers recommend them below this percentage (0–100). |
| `minScore` | integer | no | 0 | Great Guys only: drop companies with an overall score below this (0–10). |

68 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "source": "houzz",
  "mode": "houzzSearch",
  "city": "Los Angeles, CA",
  "maxItems": 25,
  "locationSlug": "chicago-il",
  "size": "20",
  "wasteType": "construction-dumpster-rental",
  "homeGuideCategory": "house-cleaning",
  "zipCode": "90210",
  "pestWorldCountry": "Canada",
  "snupitCategory": "builders",
  "snupitCity": "johannesburg",
  "budgetDumpsterLocation": "dallas-tx",
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.4:

| Field | Label |
|---|---|
| `source` | Source |
| `companyName` | Company Name |
| `title` | Title |
| `category` | Category |
| `city` | City |
| `state` | State |
| `ratingValue` | Rating Value |
| `reviewCount` | Review Count |
| `phoneNumber` | Phone Number |

The full dataset has 12 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/houzz-pro-directory-finder-by-city-and-category.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
