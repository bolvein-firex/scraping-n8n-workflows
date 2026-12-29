# Food Delivery Menu Scraper: Foodpanda, Talabat, Rappi & More: free n8n workflow

A free n8n workflow that runs the [Food Delivery Menu Scraper: Foodpanda, Talabat, Rappi & More](https://apify.com/crawlyth-forge/foodpanda-restaurant-discovery-and-full-menu) Apify Actor and returns `source`, `name`, `cuisines`, `rating`, `isOpen` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Food delivery menu scraper
- Platform: Food
- Workflow file: [workflows/food-delivery-menu-scraper-foodpanda-talabat-rappi-and-more.json](../workflows/food-delivery-menu-scraper-foodpanda-talabat-rappi-and-more.json) (import link: `https://scraperfinder.com/n8n/food-delivery-menu-scraper-foodpanda-talabat-rappi-and-more.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/food-delivery-menu-scraper-foodpanda-talabat-rappi-and-more/
- Actor: https://apify.com/crawlyth-forge/foodpanda-restaurant-discovery-and-full-menu
- Agent skill for the same Actor: https://scraperfinder.com/skills/food-delivery-menu-scraper-foodpanda-talabat-rappi-and-more/

## What it does

Scrape restaurants, grocery and pharmacy vendors with full menus, prices, ratings, fees and ETAs from Foodpanda, Talabat, Rappi, Chowdeck, Glovo and Swiggy across Asia, the Middle East, Latin America, Africa and Europe.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Which delivery platform to scrape. Leave on auto to detect the platform from pasted URLs (defaults to Foodpanda when no URL is given). |
| `restaurantUrls` | array | no |  | URL mode: one or more restaurant or vendor page URLs. Supported hosts are foodpanda.*, talabat.com, rappi.com.*, chowdeck.com, glovoapp.com and swiggy.com. |
| `vendorIds` | array | no |  | Menu or detail mode by ID: Foodpanda vendor codes are also accepted as URLs; Talabat branch IDs, Rappi store IDs, Chowdeck vendor IDs, Glovo or Swiggy IDs work when their platform… |
| `cityPageUrl` | string | no |  | Foodpanda discovery mode: a Foodpanda city or listing URL (for example `https://www.foodpanda.sg/restaurants/new/`). Country and coordinates are extracted automatically. |
| `areas` | array | no |  | Talabat discovery mode: delivery area IDs, slugs, names or Talabat area URLs. Example: jumeirah-lakes-towers-jlt, 1308 or… |
| `searchQueries` | array | no |  | Keyword search: platform-specific search on Talabat, Swiggy, Rappi and Glovo; vendor-name and cuisine matching on Foodpanda and Chowdeck. Leave empty to browse without a keyword. |
| `city` | string | no |  | Discovery mode: city, locality or micro-zone name. Works with the selected platform (for example Singapore or Karachi for Foodpanda; Lima, Ciudad de Mexico or Sao Paulo for Rappi… |
| `country` | string | no |  | Market code. Foodpanda: sg, bd, pk, hk, my, ph, tw, kh, mm, la. Talabat: uae, kuwait, ksa, qatar, bahrain, oman, jordan, egypt. Rappi: mx, pe, ar, cl, uy, ec, br, co, cr. |
| `latitude` | number | no |  | Discovery mode: decimal latitude of the search centre for Foodpanda, Rappi or Swiggy. Use with longitude (and country for Foodpanda). |
| `longitude` | number | no |  | Discovery mode: decimal longitude of the search centre for Foodpanda, Rappi or Swiggy. Use with latitude. |
| `radiusKm` | number | no | 3 | Foodpanda discovery mode: radius around the resolved location in kilometres. |
| `cuisines` | array | no |  | Keep only vendors matching these cuisines. Accepts cuisine names, slugs or Foodpanda cuisine IDs; multiple values are matched against the vendor's cuisine list. |

20 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "restaurantUrls": [
    "https://www.foodpanda.sg/restaurant/m3jj/mcdonalds-ang-mo-kio"
  ],
  "maxItemsPerRestaurant": 25,
  "maxRestaurants": 5,
  "searchQueries": [
    "restaurants in New York, NY"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItemsPerRestaurant` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.2.1:

| Field | Label |
|---|---|
| `source` | Platform |
| `name` | Vendor |
| `cuisines` | Cuisines |
| `rating` | Rating |
| `vendorType` | Type |
| `isOpen` | Open |
| `deliveryFee` | Delivery Fee |
| `minimumOrder` | Min Order |
| `estimatedDeliveryTime` | ETA |
| `city` | City |
| `country` | Country |

The full dataset has 62 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/food-delivery-menu-scraper-foodpanda-talabat-rappi-and-more.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
