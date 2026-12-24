# Thumbtack Pro Vetting & Hire Signal Scraper: free n8n workflow

A free n8n workflow that runs the [Thumbtack Pro Vetting & Hire Signal Scraper](https://apify.com/dataspryva/thumbtack-pro-vetting-and-hire-signal-scraper) Apify Actor and returns `businessName`, `serviceCategory`, `rating`, `reviewCount`, `hireCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Thumbtack pro vetting scraper
- Platform: Thumbtack
- Workflow file: [workflows/thumbtack-pro-vetting-and-hire-signal-scraper.json](../workflows/thumbtack-pro-vetting-and-hire-signal-scraper.json) (import link: `https://scraperfinder.com/n8n/thumbtack-pro-vetting-and-hire-signal-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/thumbtack-pro-vetting-and-hire-signal-scraper/
- Actor: https://apify.com/dataspryva/thumbtack-pro-vetting-and-hire-signal-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/thumbtack-pro-vetting-and-hire-signal-scraper/

## Watch the Short

- [Stop copying cleaning pro profiles by hand](https://www.youtube.com/shorts/zVHuEmGEoNE)

## What it does

Search Thumbtack service pros by category and city, paginate across locations and sort orders, or fetch profile URLs. Returns ratings, hires, response time, Top Pro and background-check status, years in business, services and review excerpts.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Choose how to find pros: a category + location search, a nationwide category sweep, direct profile URLs, or front-door category URLs. |
| `category` | string | no | house-cleaning | Thumbtack service category used by search and byCategory modes. |
| `state` | string | no | CA | Two-letter state code for the primary search location (mode=search). |
| `city` | string | no | san-francisco | City slug or `City, ST` for the primary search location, e.g. `san-francisco`, `new-york`, or `Austin, TX`. |
| `locations` | array | no | [] | Optional list of extra `City, ST` locations. Each becomes its own search page and results are deduplicated, so this is how you paginate past a single city's preview. |
| `profileUrls` | array | no | [] | Thumbtack pro profile URLs for mode=byProfile, e.g. `https://www.thumbtack.com/ca/san-francisco/house-cleaning/example/service/123456`. |
| `startUrls` | array | no | [] | Thumbtack front-door category URLs for mode=byUrl, e.g. `https://www.thumbtack.com/tx/austin/plumbers`. |
| `sortBy` | string | no | recommended | Server-side order applied to each category page before filters run. |
| `minRating` | number | no |  | Keep only pros rated at or above this value (0-5). |
| `minReviews` | integer | no |  | Keep only pros with at least this many customer reviews. |
| `minHires` | integer | no |  | Keep only pros hired at least this many times through Thumbtack. |
| `topProOnly` | boolean | no | false | Keep only pros carrying the Top Pro badge. |

5 more optional fields on the Actor's Input tab.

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
| `businessName` | Business Name |
| `serviceCategory` | Service Category |
| `rating` | Rating |
| `reviewCount` | Review Count |
| `hireCount` | Hire Count |
| `responseTimeHours` | Response Time Hours |
| `topPro` | Top Pro |
| `isBackgroundChecked` | Is Background Checked |
| `city` | City |
| `state` | State |
| `profileUrl` | Profile Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/thumbtack-pro-vetting-and-hire-signal-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
