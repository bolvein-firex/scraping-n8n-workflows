# Apartments.com, ApartmentFinder, Zumper & RentCafe Rentals: free n8n workflow

A free n8n workflow that runs the [Apartments.com, ApartmentFinder, Zumper & RentCafe Rentals](https://apify.com/dataspryva/apartments-com-rental-listing-and-floor-plan) Apify Actor and returns `source`, `name`, `priceMin`, `priceMax`, `priceCurrency` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Apartments.com, ApartmentFinder, zumper
- Platform: Apartments.com
- Workflow file: [workflows/apartments-com-rental-listing-and-floor-plan-scraper.json](../workflows/apartments-com-rental-listing-and-floor-plan-scraper.json) (import link: `https://scraperfinder.com/n8n/apartments-com-rental-listing-and-floor-plan-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/apartments-com-rental-listing-and-floor-plan-scraper/
- Actor: https://apify.com/dataspryva/apartments-com-rental-listing-and-floor-plan
- Agent skill for the same Actor: https://scraperfinder.com/skills/apartments-com-rental-listing-and-floor-plan-scraper/

## Watch the Short

- [See the rent range before the tour](https://www.youtube.com/shorts/YvLah5jotOg)

## What it does

Search US apartment rentals on Apartments.com, ApartmentFinder, Zumper and RentCafe by city, ZIP or URL. Get rent by bedroom, floor plans, units, fees, rent specials, amenities, pet policies, office contacts and photos.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | apartments | Where to search: `apartments` (Apartments.com), `apartmentfinder`, `zumper`, `rentcafe`, or `auto` (detect from pasted URLs; defaults to Apartments.com for city searches). |
| `mode` | string | no | search | How to find listings: `search` uses a city, ZIP or location plus filters; `urls` uses pasted listing or search URLs across any supported site; `listingKeys` looks up… |
| `searchLocation` | string | no |  | US city and state (`Austin, TX`), 5-digit ZIP (`78701`), or a site city slug. Used only in search mode. |
| `bedrooms` | string | no | any | Match listings with at least one floor plan of this bedroom count. |
| `minBeds` | integer | no |  | Keep listings whose bedroom range reaches at least this count. Leave unset for no minimum. |
| `maxBeds` | integer | no |  | Keep listings whose smallest floor plan is at most this count. Leave unset for no maximum. |
| `bathrooms` | string | no | any | Match listings with a floor plan at or above this bathroom count. |
| `priceMin` | integer | no |  | Lowest monthly rent to include. Leave unset for no minimum. |
| `priceMax` | integer | no |  | Highest monthly rent to include. Leave unset for no maximum. |
| `sqftMin` | integer | no |  | Smallest floor plan to include. Leave unset for no minimum. |
| `sqftMax` | integer | no |  | Largest floor plan to include. Leave unset for no maximum. |
| `propertyType` | string | no | any | Restrict results to one property type. |

15 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchLocation": "New York, NY",
  "maxItems": 25,
  "maxPages": 1
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.2:

| Field | Label |
|---|---|
| `source` | Source |
| `name` | Name |
| `address` | Address |
| `city` | City |
| `state` | State |
| `zipCode` | Zip Code |
| `priceMin` | Price Min |
| `priceMax` | Price Max |
| `priceCurrency` | Price Currency |
| `bedsMin` | Beds Min |
| `bedsMax` | Beds Max |
| `propertyType` | Property Type |
| `rating` | Rating |
| `photoCount` | Photo Count |
| `propertyManager` | Property Manager |
| `phoneNumber` | Phone Number |
| `url` | Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/apartments-com-rental-listing-and-floor-plan-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
