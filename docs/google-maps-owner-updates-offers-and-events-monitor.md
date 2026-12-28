# Google Maps Owner Updates, Offers & Events Monitor: free n8n workflow

A free n8n workflow that runs the [Google Maps Owner Updates, Offers & Events Monitor](https://apify.com/xyrelith-data/google-maps-business-posts) Apify Actor and returns `status`, `businessName`, `title`, `text`, `publishedAt` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google Maps owner updates, offers
- Platform: Google Maps
- Workflow file: [workflows/google-maps-owner-updates-offers-and-events-monitor.json](../workflows/google-maps-owner-updates-offers-and-events-monitor.json) (import link: `https://scraperfinder.com/n8n/google-maps-owner-updates-offers-and-events-monitor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-maps-owner-updates-offers-and-events-monitor/
- Actor: https://apify.com/xyrelith-data/google-maps-business-posts
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-maps-owner-updates-offers-and-events-monitor/

## What it does

Collect the updates, offers and events a business publishes on Google Maps. Search a market or paste place links, read post text, dates, photos, videos and call-to-action buttons, audit posting activity, and emit only new posts on scheduled runs.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `placeInputs` | array | no | [] | One business per line. A Google Maps place link (full or maps.app.goo.gl short link), a Place ID (ChIJ...), a CID, a 0x...:0x... |
| `searchTerms` | array | no | [] | Business types or keywords to search on Google Maps, for example "dentist" or "car dealership". Each term is combined with the location below. |
| `location` | string | no |  | A city, region or address added to every search term (for example "Austin, TX"). You can also enter coordinates as "lat,lng" to anchor the map. |
| `maxPlacesPerSearch` | integer | no | 10 | How many businesses Google Maps lists first for each search term are read. |
| `maxPostsPerPlace` | integer | no | 10 | How many of the newest posts are read for each business. This is the reading window; the post type and date filters are applied inside it. |
| `postTypes` | array | no | [] | Only deliver these kinds of post. Leave empty for every kind. |
| `postedWithinDays` | integer | no | 0 | Deliver only posts published in the last N days. Use 0 for posts of any age. |
| `maxItems` | integer | no | 500 | Stop after this many rows. Summary rows count toward the limit, and a summary row is written before that business's posts. |
| `includePosts` | boolean | no | true | Write one row per post. Turn this off for an activity-only audit. |
| `includePlaceSummaries` | boolean | no | true | Write one activity row per business, including businesses with no posts. A business with no posts gets a zero-post row, never an error. |
| `onlyNewPosts` | boolean | no | false | Monitor mode. Posts already delivered under the same monitor name are skipped, so a scheduled run reports only what is new. |
| `monitorName` | string | no | default | Use a different name for each independent schedule or market you monitor. The name keeps their seen-post histories separate. |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "placeInputs": [
    "ChIJG8JxzsbHwoARAywbA13iB5E"
  ],
  "maxPlacesPerSearch": 3,
  "maxPostsPerPlace": 2,
  "maxItems": 25,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.5:

| Field | Label |
|---|---|
| `postType` | postType |
| `status` | status |
| `businessName` | businessName |
| `title` | title |
| `text` | text |
| `publishedAt` | publishedAt |
| `ctaLabel` | ctaLabel |
| `daysSinceLastPost` | daysSinceLastPost |
| `searchTerm` | searchTerm |

The full dataset has 53 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `placeId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-maps-owner-updates-offers-and-events-monitor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
