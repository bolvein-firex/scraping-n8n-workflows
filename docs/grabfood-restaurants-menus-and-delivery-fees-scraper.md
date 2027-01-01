# GrabFood Restaurants, Menus & Delivery Fees Scraper: free n8n workflow

A free n8n workflow that runs the [GrabFood Restaurants, Menus & Delivery Fees Scraper](https://apify.com/crawlyth-forge/grab-food-scraper) Apify Actor and returns `name`, `cuisineText`, `rating`, `voteCount`, `distanceKm` and more as clean, deduped rows for Google Sheets or your next node.

- Job: GrabFood restaurants, menus scraper
- Platform: GrabFood
- Workflow file: [workflows/grabfood-restaurants-menus-and-delivery-fees-scraper.json](../workflows/grabfood-restaurants-menus-and-delivery-fees-scraper.json) (import link: `https://scraperfinder.com/n8n/grabfood-restaurants-menus-and-delivery-fees-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/grabfood-restaurants-menus-and-delivery-fees-scraper/
- Actor: https://apify.com/crawlyth-forge/grab-food-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/grabfood-restaurants-menus-and-delivery-fees-scraper/

## What it does

Scrape GrabFood restaurants, menus and delivery details across Southeast Asia. Search by location, keyword or cuisine, open merchant menus, and get ratings, fees, hours, addresses, promos and menu items.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `country` | string | no | SG | GrabFood market to search. Thailand is supported for restaurant discovery; its web menu endpoint is disabled by Grab and menu lookups return a clear status instead. |
| `locations` | array | no | [] | Delivery points as 'latitude,longitude' or free-text addresses (for example '1.287953,103.851784' or 'Orchard Road, Singapore'). |
| `searchQueries` | array | no | [] | Restaurant names, dishes or keywords (for example 'pizza', 'sushi', 'chicken rice'). Leave empty to list everything delivering nearby. |
| `cuisines` | array | no | [] | Cuisine terms searched separately and merged with your queries, such as 'Chinese', 'Malay', 'Indian', 'Japanese', 'Korean', 'Thai', 'Western', 'Burgers', 'Pizza', 'Halal' or… |
| `merchantUrls` | array | no | [] | Menu lookup mode. Paste GrabFood restaurant URLs or merchant IDs; the country is detected from each URL. When filled, location search is skipped. |
| `maxItems` | integer | no | 50 | Stop after this many restaurants. Menus are nested inside each restaurant record. |
| `includeMenu` | boolean | no | false | Fetch the complete menu for every restaurant: categories, item names, descriptions, prices, discounts, availability, images and top-seller labels. |
| `includeDetails` | boolean | no | true | Fetch each restaurant's detail page for the full street address, opening hours, dietary tags and canonical URL. Turn off for the fastest, cheapest run. |
| `minRating` | number | no |  | Drop restaurants rated below this value (Grab scale, 0-5). Restaurants without a rating are kept. |
| `maxDeliveryFee` | number | no |  | Drop restaurants whose effective delivery fee exceeds this amount in local currency units (for example 5 for S$5.00). Free delivery counts as 0. |
| `halalOnly` | boolean | no | false | Keep only restaurants labelled halal by GrabFood. |
| `vegetarianOnly` | boolean | no | false | Keep only restaurants with a vegetarian label. This forces restaurant detail lookups. |

1 more optional field on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "includeDetails": false
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `merchantId` | Merchant Id |
| `name` | Name |
| `cuisineText` | Cuisine Text |
| `rating` | Rating |
| `voteCount` | Vote Count |
| `distanceKm` | Distance Km |
| `estimatedDeliveryTimeMinutes` | Estimated Delivery Time Minutes |
| `deliveryFeeDisplay` | Delivery Fee Display |
| `address` | Address |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/grabfood-restaurants-menus-and-delivery-fees-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
