# Google Maps Restaurant Menu & Popular Dish Extractor: free n8n workflow

A free n8n workflow that runs the [Google Maps Restaurant Menu & Popular Dish Extractor](https://apify.com/dataspryva/google-maps-restaurant-menu-and-popular-dish) Apify Actor and returns `businessName`, `placeUrl`, `priceText`, `price`, `placeRating` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google Maps restaurant menu scraper
- Platform: Google Maps
- Workflow file: [workflows/google-maps-restaurant-menu-and-popular-dish-extractor.json](../workflows/google-maps-restaurant-menu-and-popular-dish-extractor.json) (import link: `https://scraperfinder.com/n8n/google-maps-restaurant-menu-and-popular-dish-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-maps-restaurant-menu-and-popular-dish-extractor/
- Actor: https://apify.com/dataspryva/google-maps-restaurant-menu-and-popular-dish
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-maps-restaurant-menu-and-popular-dish-extractor/

## Watch the Short

- [Your restaurant menu leads are in tabs](https://www.youtube.com/shorts/4QaUxl0V_kY)

## What it does

Extract a restaurant's menu items from its Google Maps place page - dish name, photo, Popular badge, menu section, and an external menu link when the business has one.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | byPlace | How to choose restaurants: paste place URLs/IDs or run a Google Maps search query. |
| `placeUrls` | array | no | [] | One restaurant per line (mode=byPlace). Accepts Google Maps place URLs, short maps.app.goo.gl links, canonical ChIJ Place IDs, and 0x…:0x… feature IDs. |
| `searchQueries` | array | no | [] | Cuisine + city queries, e.g. `italian restaurant, New York` or `sushi in Austin` (mode=bySearch). Each query returns up to Max places per query. |
| `maxPlacesPerQuery` | integer | no | 20 | Maximum restaurants to process from each search query (mode=bySearch). |
| `maxItemsPerPlace` | integer | no | 100 | Maximum menu rows to return for each restaurant. |
| `language` | string | no | en | Language used for Google Maps place lookups and search results. |
| `includePlacesWithoutMenu` | boolean | no | true | Return one summary row for a restaurant whose menu cannot be read, so every input place is accounted for. |
| `includePopularDishes` | boolean | no | false | Also check Google's own inline menu when it is available and mark dishes Google labels Popular. This uses a browser and is slower. |

Starter input (edit it in **Configure input**):

```json
{
  "placeUrls": [
    "https://www.google.com/maps/place/Sicily+Osteria/@40.7601601,-73.9891863,17z/data=!3m1!4b1!4m6!3m5!1s0x89c25932322b79d3:0x7c085aeae6751161!8m2!3d40.7601601!4d-73.9891863"
  ],
  "maxPlacesPerQuery": 25,
  "maxItemsPerPlace": 3
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPlacesPerQuery` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `businessName` | Business |
| `placeId` | Place ID |
| `featureId` | Feature ID |
| `placeUrl` | Google Maps URL |
| `menuFound` | Menu Found |
| `menuSource` | Menu Source |
| `menuProvider` | Menu Provider |
| `menuSurfaceRendered` | Google Menu Surface Rendered |
| `itemCount` | Item Count |
| `totalItems` | Total Items |
| `itemName` | Item |
| `menuSection` | Menu Section |
| `itemDescription` | Description |
| `priceText` | Price |
| `price` | Price Value |
| `currency` | Currency |
| `isPopular` | Popular |
| `itemImage` | Photo |
| `rank` | Rank |
| `menuUrl` | Menu URL |
| `menuCategories` | Menu Sections |
| `placeAddress` | Address |
| `placeRating` | Rating |
| `placeReviewCount` | Reviews |
| `placePriceLevel` | Price Level |
| `placeCategories` | Categories |
| `placeWebsite` | Website |
| `latitude` | Latitude |
| `longitude` | Longitude |
| `popularDishes` | Popular Dishes |

The full dataset has 3 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `placeId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-maps-restaurant-menu-and-popular-dish-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
