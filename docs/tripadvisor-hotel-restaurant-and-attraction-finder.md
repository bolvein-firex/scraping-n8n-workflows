# Tripadvisor, Atlas Obscura & Pet-Friendly Travel Finder: free n8n workflow

A free n8n workflow that runs the [Tripadvisor, Atlas Obscura & Pet-Friendly Travel Finder](https://apify.com/nimbryxo-studio/tripadvisor-hotel-restaurant-and-attraction-finder) Apify Actor and returns `source`, `name`, `title`, `rating`, `reviewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Tripadvisor, atlas obscura
- Platform: TripAdvisor
- Workflow file: [workflows/tripadvisor-hotel-restaurant-and-attraction-finder.json](../workflows/tripadvisor-hotel-restaurant-and-attraction-finder.json) (import link: `https://scraperfinder.com/n8n/tripadvisor-hotel-restaurant-and-attraction-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/tripadvisor-hotel-restaurant-and-attraction-finder/
- Actor: https://apify.com/nimbryxo-studio/tripadvisor-hotel-restaurant-and-attraction-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/tripadvisor-hotel-restaurant-and-attraction-finder/

## Watch the Short

- [Build your restaurant lead list without the tabs](https://www.youtube.com/shorts/3i9W8Dz2Sf4)

## What it does

Search Tripadvisor hotels, restaurants and attractions with full reviews, discover Atlas Obscura offbeat places, find DogTrekker pet-friendly lodging, trails and parks, and pull OpenStreetMap POIs plus MICHELIN Guide restaurants with awards, cuisines, hours and booking links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | search finds ranked places from a query; details reads one place per URL or ID; reviews exports review rows with optional filters. |
| `query` | string | no |  | What to search for, for example 'hotels in New York', 'restaurants Paris' or 'Eiffel Tower'. |
| `location` | string | no |  | Optional destination used with query, for example 'New York' or 'Paris'. When set, query can be just 'hotels' or 'restaurants'. |
| `startUrls` | array | no |  | Tripadvisor place URLs (Hotel_Review, Restaurant_Review or Attraction_Review) or numeric location IDs. Used by details and reviews modes. |
| `maxItems` | integer | no | 20 | Maximum search results, detail places, or review target places to process. One place can return many reviews. |
| `includeDetails` | boolean | no | true | Fetches amenities and a larger photo for place rows. HTML enrichment is used in details mode when the JSON fields are missing. |
| `maxReviews` | integer | no | 20 | Reviews to collect for each target place in reviews mode. Upstream returns 20 per request; the actor paginates until this cap. |
| `reviewSort` | string | no | MOST_RECENT | Order of the review stream. Attractions automatically use DETAILED for MOST_RECENT so product reviews do not mix into the attraction's own reviews. |
| `reviewRating` | string | no | ANY | Only return reviews with this bubble rating. |
| `reviewLanguage` | string | no | ANY | Only return reviews written in this language. |
| `reviewTripType` | string | no | ANY | Only return reviews from this traveler type. |
| `reviewMonth` | string | no | ANY | Only return reviews submitted in this month. |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "query": "Eiffel Tower",
  "maxItems": 25,
  "includeDetails": false,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.4:

| Field | Label |
|---|---|
| `source` | Source |
| `name` | Name |
| `title` | Title |
| `rating` | Rating |
| `reviewCount` | Reviews |
| `ranking` | Ranking |
| `address` | Address |
| `author` | Author |
| `date` | Date |

The full dataset has 16 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `placeId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/tripadvisor-hotel-restaurant-and-attraction-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
