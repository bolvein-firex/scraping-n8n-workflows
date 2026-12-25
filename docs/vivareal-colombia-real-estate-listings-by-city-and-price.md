# VivaReal Brazil Real Estate Listings by City & Price: free n8n workflow

A free n8n workflow that runs the [VivaReal Brazil Real Estate Listings by City & Price](https://apify.com/dataspryva/vivareal-colombia-real-estate-listings-by-city) Apify Actor and returns `title`, `price`, `condoFee`, `area`, `totalArea` and more as clean, deduped rows for Google Sheets or your next node.

- Job: VivaReal brazil real estate listings
- Platform: VivaReal
- Workflow file: [workflows/vivareal-colombia-real-estate-listings-by-city-and-price.json](../workflows/vivareal-colombia-real-estate-listings-by-city-and-price.json) (import link: `https://scraperfinder.com/n8n/vivareal-colombia-real-estate-listings-by-city-and-price.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/vivareal-colombia-real-estate-listings-by-city-and-price/
- Actor: https://apify.com/dataspryva/vivareal-colombia-real-estate-listings-by-city
- Agent skill for the same Actor: https://scraperfinder.com/skills/vivareal-colombia-real-estate-listings-by-city-and-price/

## Watch the Short

- [Put apartment prices in one sheet](https://www.youtube.com/shorts/F1klh4jCh3Q)

## What it does

Scrape VivaReal Brazil by city and neighborhood for sale or rent. Get BRL prices, condo fee, IPTU, areas, rooms, coordinates, amenities, all photos, advertiser contacts, WhatsApp, and listing URLs. Look up listings by URL or ID for full details.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | sale | Search a Brazilian city for sale/rent listings, or fetch specific listings by URL or ID. |
| `city` | string | no | São Paulo | Brazilian city to search, for example São Paulo, Rio de Janeiro, or Belo Horizonte. Use with State. |
| `state` | string | no | SP | Brazilian state (UF) that contains the city. |
| `neighborhood` | string | no |  | Optional neighborhood within the city, for example Pinheiros or Copacabana. |
| `propertyType` | string | no | ANY | Filter by property type. Legacy values TERRAIN and COMMERCIAL still work. |
| `usageType` | string | no | ANY | Residential, commercial, or any usage. |
| `listingType` | string | no | USED | Used resale listings, new-development listings, or both. |
| `priceMin` | integer | no |  | Minimum price in Brazilian reais. Not Colombian pesos. |
| `priceMax` | integer | no |  | Maximum price in Brazilian reais. Not Colombian pesos. |
| `bedroomsMin` | integer | no |  | Minimum number of bedrooms. |
| `bedroomsMax` | integer | no |  | Maximum number of bedrooms. |
| `bathroomsMin` | integer | no |  | Minimum number of bathrooms. |

7 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "sale"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `title` | Title |
| `price` | Price |
| `currency` | Currency |
| `condoFee` | Condo Fee |
| `area` | Area |
| `totalArea` | Total Area |
| `bedrooms` | Bedrooms |
| `bathrooms` | Bathrooms |
| `parkingSpaces` | Parking Spaces |
| `city` | City |
| `neighborhood` | Neighborhood |
| `propertyType` | Property Type |
| `listingUrl` | Listing Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `listingUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/vivareal-colombia-real-estate-listings-by-city-and-price.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
