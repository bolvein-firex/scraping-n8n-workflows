# Google Hotels & HomeToGo Vacation Rental Price Finder: free n8n workflow

A free n8n workflow that runs the [Google Hotels & HomeToGo Vacation Rental Price Finder](https://apify.com/xyrelith-data/google-hotels-scraper) Apify Actor and returns `source`, `name`, `guestRating`, `nightlyPrice`, `priceCurrency` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google hotels
- Platform: Google
- Workflow file: [workflows/google-hotels-and-hometogo-vacation-rental-price-finder.json](../workflows/google-hotels-and-hometogo-vacation-rental-price-finder.json) (import link: `https://scraperfinder.com/n8n/google-hotels-and-hometogo-vacation-rental-price-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-hotels-and-hometogo-vacation-rental-price-finder/
- Actor: https://apify.com/xyrelith-data/google-hotels-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-hotels-and-hometogo-vacation-rental-price-finder/

## What it does

Compare hotel and vacation rental prices from Google Hotels, HomeToGo, CozyCozy, Sonder, Trip.com and Trivago by destination and dates, with prices, star class, guest ratings, amenities, coordinates and provider offers.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. Search/browse modes take destinations; URL/ID modes take `urls`. Each source maps its supported modes (see the README table). |
| `source` | string | no | auto | Which site to query. Auto detects the site from pasted URLs and otherwise uses Google Hotels, so existing Google tasks keep working. |
| `destinations` | array | no | ["Paris"] | One or more cities, areas, landmarks or hotel names. Used by search/browse modes. Plain names get 'hotels in ' or 'vacation rentals in ' for Google. |
| `urls` | array | no | [] | Property, catalog, hotel-detail or destination URLs (or bare IDs) for URL/ID modes. Works across all sources. |
| `locationId` | string | no |  | A HomeToGo destination/location ID or search URL (mode=searchByLocationId). |
| `city` | string | no |  | Sonder city for mode=browseByCity. |
| `cityId` | integer | no |  | Exact Trip.com geo code. Overrides the destination name for Trip.com searches. |
| `checkInDate` | string | no |  | YYYY-MM-DD. Empty defaults to tomorrow (Google/Trip.com/Trivago); HomeToGo can search without dates. |
| `checkOutDate` | string | no |  | YYYY-MM-DD. Empty defaults to check-in + 2 nights (Google/Trivago) or + 1 night (Trip.com). |
| `nights` | integer | no |  | Length of stay when check-out is empty (HomeToGo defaults to 7; Trip.com 1). |
| `adults` | integer | no | 2 | Adults per room (or total guests for vacation-rental sources). |
| `children` | integer | no | 0 | Number of children (Google occupancy). |

30 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "propertyType": "hotels",
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `name` | Name |
| `propertyType` | Property Type |
| `guestRating` | Guest Rating |
| `nightlyPrice` | Nightly Price |
| `priceCurrency` | Price Currency |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-hotels-and-hometogo-vacation-rental-price-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
