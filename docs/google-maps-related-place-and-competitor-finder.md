# Google Maps Related Place & Competitor Finder: free n8n workflow

A free n8n workflow that runs the [Google Maps Related Place & Competitor Finder](https://apify.com/dataspryva/google-maps-related-place-and-competitor-finder) Apify Actor and returns `relationMode`, `relationQuery`, `totalScore`, `reviewsCount`, `phone` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google Maps related place
- Platform: Google Maps
- Workflow file: [workflows/google-maps-related-place-and-competitor-finder.json](../workflows/google-maps-related-place-and-competitor-finder.json) (import link: `https://scraperfinder.com/n8n/google-maps-related-place-and-competitor-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-maps-related-place-and-competitor-finder/
- Actor: https://apify.com/dataspryva/google-maps-related-place-and-competitor-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-maps-related-place-and-competitor-finder/

## What it does

Find places Google Maps shows as related to a business, hotel, or landmark, or discover same-category places near it. Batch URLs, Place IDs, or name queries and get ratings, reviews, contacts, images, distance, and explicit relation provenance.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | byPlace | Choose how to enter the source places. |
| `placeUrls` | array | no |  | Google Maps place URLs, canonical ChIJ Place IDs, or legacy 0x…:0x… feature IDs. Mixed values are allowed (mode=byPlace). |
| `searchQueries` | array | no |  | Business, hotel, or landmark names to resolve and analyze (mode=byQuery). |
| `location` | string | no |  | City or area appended to every place name (mode=byQuery). |
| `maxItems` | integer | no | 100 | Maximum number of similar places to return across all sources. |
| `similaritySource` | string | no | auto | Auto uses Google's related carousel and falls back to same-category nearby places when the carousel has fewer than Min similar. Carousel never uses the fallback. |
| `minSimilar` | integer | no | 5 | In auto mode, use the same-category fallback when the carousel has fewer usable rows than this number and cannot already fill Max results. |
| `categoryOverride` | string | no |  | Use this category for the same-category fallback instead of the source place's own category. |
| `minRating` | number | no |  | Drop related places rated below this value. Places without a published rating are dropped when this is above zero. |
| `minReviews` | integer | no |  | Drop related places with fewer than this many reviews. |
| `maxDistanceKm` | number | no |  | Keep only related places within this straight-line distance from the source. Requires published coordinates. |
| `categoryFilter` | string | no |  | Keep only places whose category list contains this text (case-insensitive). |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "placeUrls": [
    "https://www.google.com/maps/place/The+Ritz+London/@51.5070782,-0.1416273,17z/data=!3m1!4b1!4m6!3m5!1s0x48760529d30fc857:0x596135811e044014!8m2!3d51.5070782!4d-0.1416273!16zL20vMDQ3enJ2?hl=en"
  ],
  "maxItems": 25,
  "minSimilar": 1,
  "includeDetails": false,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `relationMode` | Relation |
| `relationQuery` | Relation Query |
| `relatedSectionType` | Related Section Type |
| `rank` | Rank |
| `name` | Related Place |
| `placeId` | Place Id |
| `featureId` | Feature Id |
| `kgmid` | Kgmid |
| `cid` | Cid |
| `categoryName` | Category |
| `categories` | Categories |
| `totalScore` | Rating |
| `reviewsCount` | Reviews |
| `address` | Address |
| `website` | Website |
| `phone` | Phone |
| `photoCount` | Photo Count |
| `plusCode` | Plus Code |
| `distanceMeters` | Distance (m) |
| `distance` | Distance |
| `price` | Price |
| `description` | Description |
| `latitude` | Latitude |
| `longitude` | Longitude |
| `image` | Image |
| `sourceBusinessName` | Source Business |
| `sourcePlaceId` | Source Place Id |
| `sourceFeatureId` | Source Feature Id |
| `sourceCategory` | Source Category |
| `sourceLongitude` | Source Longitude |
| `sourceLatitude` | Source Latitude |
| `sourceAddress` | Source Address |
| `sourcePlaceUrl` | Source Place Url |
| `googleMapsUrl` | Maps URL |

The full dataset has 3 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `placeId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-maps-related-place-and-competitor-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
