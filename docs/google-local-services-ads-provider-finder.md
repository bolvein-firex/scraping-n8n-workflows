# Google Local Services Ads Provider Finder: free n8n workflow

A free n8n workflow that runs the [Google Local Services Ads Provider Finder](https://apify.com/xyrelith-data/google-local-services-ads) Apify Actor and returns `name`, `category`, `rating`, `reviewCount`, `phone` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google local services ads provider
- Platform: Google
- Workflow file: [workflows/google-local-services-ads-provider-finder.json](../workflows/google-local-services-ads-provider-finder.json) (import link: `https://scraperfinder.com/n8n/google-local-services-ads-provider-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-local-services-ads-provider-finder/
- Actor: https://apify.com/xyrelith-data/google-local-services-ads
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-local-services-ads-provider-finder/

## What it does

Find Google Local Services Ads providers by trade and city or ZIP. Returns ratings, review counts and histograms, years in business, hours, highlights, response times, phone numbers, stable Google IDs and profile links, with optional services, verification and review topics.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | Search by trade and location, run full queries, or fetch exact Google Local Services URLs. |
| `categories` | array | no | ["plumber"] | Google's LSA categories. Each selected category is searched in every location. |
| `services` | array | no | [] | Free-text trades added to the selected categories, e.g. 'water heater repair' or 'roof repair'. Each is searched in every location. |
| `locations` | array | no | ["Austin, TX"] | Cities, districts or ZIP codes, e.g. 'Austin, TX', 'Toronto, ON', 'London, UK' or '78701'. Include the state, province or country. |
| `searchQueries` | array | no | [] | Complete searches such as 'plumber in Austin, TX' or 'personal injury lawyer in Chicago, IL'. The country is detected from each query. |
| `startUrls` | array | no | [] | google.com/localservices/prolist or /profile URLs. Profile URLs return that single provider. |
| `countryCode` | string | no | auto | Country used for Google's market and the proxy exit. Auto detects from the location (US when unclear). |
| `language` | string | no | en | Interface language for result text. English works in every market. |
| `minRating` | string | no | any | Ask Google for providers at or above this rating. 'Any' keeps every provider. |
| `hours` | string | no | any | Only providers open now, open 24 hours, or open on a given weekday. |
| `minReviews` | integer | no | 0 | Skip providers with fewer reviews. 0 keeps all. |
| `minYearsInBusiness` | integer | no | 0 | Skip providers with fewer years in business. 0 keeps all. |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxProfileLookups": 0,
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.10:

| Field | Label |
|---|---|
| `name` | Name |
| `category` | Category |
| `rating` | Rating |
| `reviewCount` | Review Count |
| `yearsInBusiness` | Years In Business |
| `serviceArea` | Service Area |
| `hoursSummary` | Hours Summary |
| `phone` | Phone |

The full dataset has 8 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-local-services-ads-provider-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
