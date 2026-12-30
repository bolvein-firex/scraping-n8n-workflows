# DoorDash Restaurant Finder & Customer Review Extractor: free n8n workflow

A free n8n workflow that runs the [DoorDash Restaurant Finder & Customer Review Extractor](https://apify.com/crawlyth-forge/doordash-restaurant-finder-customer-reviews) Apify Actor and returns `storeName`, `averageRating`, `ratingCount`, `cuisines`, `priceRange` and more as clean, deduped rows for Google Sheets or your next node.

- Job: DoorDash restaurant scraper
- Platform: DoorDash
- Workflow file: [workflows/doordash-restaurant-finder-and-customer-review-extractor.json](../workflows/doordash-restaurant-finder-and-customer-review-extractor.json) (import link: `https://scraperfinder.com/n8n/doordash-restaurant-finder-and-customer-review-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/doordash-restaurant-finder-and-customer-review-extractor/
- Actor: https://apify.com/crawlyth-forge/doordash-restaurant-finder-customer-reviews
- Agent skill for the same Actor: https://scraperfinder.com/skills/doordash-restaurant-finder-and-customer-review-extractor/

## What it does

Find DoorDash restaurants by city, address or search keyword, or pull store details and public customer reviews from store URLs and IDs. Returns cuisines, ratings, review distribution, price range, delivery fee, ETA, distance, DashPass and open-now flags, promotions, addresses and review text.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | discover | What to collect. Discover searches around a city or delivery address. City directory lists every store DoorDash shows for a city. |
| `location` | string | no | New York, NY 10001 | City or full delivery address for discover mode, for example 'New York, NY 10001' or '350 5th Ave, New York, NY 10118'. |
| `city` | string | no | new-york-ny-restaurants | City name, DoorDash city slug or city page URL for cityDirectory mode, for example 'new-york-ny-restaurants', 'New York, NY', or… |
| `searchQuery` | string | no |  | Optional keyword for discover mode, for example 'pizza', 'sushi' or 'McDonald's'. Leave empty to list every store around the location. |
| `cuisine` | string | no |  | Optional cuisine filter using one of DoorDash's common cuisine labels. Leave on Any cuisine to use only the keyword above. |
| `storeUrls` | array | no |  | DoorDash store links or numeric store IDs for stores/reviews mode. Accepts `https://www.doordash.com/store/-/,` bare store URLs, /reviews/store// links, locale-prefixed links and… |
| `maxStores` | integer | no | 20 | Maximum store records to return in discover/cityDirectory/stores mode. In reviews mode it is the maximum number of stores whose reviews are read. |
| `maxReviewsPerStore` | integer | no | 5 | Maximum public reviews to keep per store. DoorDash shows about five recent public reviews to a signed-out visitor; the full written review history is only available after signing… |
| `minRating` | number | no | 0 | Keep stores rated at least this many stars (0 means no minimum). Stores without a published rating pass through unless 'Rated stores only' is on. |
| `ratedOnly` | boolean | no | false | Drop stores that do not publish an average rating. |
| `dashPassOnly` | boolean | no | false | Keep only stores marked as DashPass partners. Store details are fetched automatically when this is on. |
| `openNowOnly` | boolean | no | false | Keep only stores DoorDash currently shows as open/available. |

4 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxStores": 3,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviewsPerStore` = 5, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `storeName` | Store Name |
| `averageRating` | Average Rating |
| `ratingCount` | Rating Count |
| `cuisines` | Cuisines |
| `priceRange` | Price Range |
| `deliveryFee` | Delivery Fee |
| `etaMinutes` | Eta Minutes |
| `distance` | Distance |
| `isDashPass` | Is Dash Pass |
| `isOpenNow` | Is Open Now |
| `reviewerName` | Reviewer Name |
| `starRating` | Star Rating |
| `reviewDate` | Review Date |
| `reviewText` | Review Text |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/doordash-restaurant-finder-and-customer-review-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
