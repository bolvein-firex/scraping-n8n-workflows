# AutoScout24, ParuVendu, OLX & Marktplaats Used Car Listings: free n8n workflow

A free n8n workflow that runs the [AutoScout24, ParuVendu, OLX & Marktplaats Used Car Listings](https://apify.com/nimbryxo-studio/autoscout24-car-search-across-9-european-markets) Apify Actor and returns `title`, `make`, `priceEur`, `priceAmount`, `priceCurrency` and more as clean, deduped rows for Google Sheets or your next node.

- Job: AutoScout24, ParuVendu, OLX
- Platform: AutoScout24
- Workflow file: [workflows/autoscout24-car-search-across-9-european-markets.json](../workflows/autoscout24-car-search-across-9-european-markets.json) (import link: `https://scraperfinder.com/n8n/autoscout24-car-search-across-9-european-markets.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/autoscout24-car-search-across-9-european-markets/
- Actor: https://apify.com/nimbryxo-studio/autoscout24-car-search-across-9-european-markets
- Agent skill for the same Actor: https://scraperfinder.com/skills/autoscout24-car-search-across-9-european-markets/

## Watch the Short

- [Price used cars against the current market](https://www.youtube.com/shorts/1r36QCIaT5w)

## What it does

Search used cars across Europe on AutoScout24 (9 markets), ParuVendu, Otomoto, Autovit, Standvirtual and Marktplaats. Filter by make, price, year, mileage, fuel and body; get specs, seller contacts, photos and listing URLs.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchCars | What to do: search by filters, fetch listing URLs, replay search URLs, read dealer inventory, or resolve listing IDs. |
| `make` | string | no |  | Car brand/manufacturer to filter by (e.g. BMW, Mercedes-Benz, Volkswagen, Audi, Toyota). |
| `model` | string | no |  | Model name to filter (e.g. 3 Series, Golf, A4). Leave empty for all models. |
| `searchQuery` | string | no |  | Free-text keyword applied to the search (e.g. panoramic, quattro). |
| `yearFrom` | integer | no |  | Minimum first registration year (1900-2026). |
| `yearTo` | integer | no |  | Maximum first registration year (1900-2026). |
| `priceFrom` | integer | no |  | Minimum price in the selected market's currency (EUR everywhere except Switzerland, which uses CHF). |
| `priceTo` | integer | no |  | Maximum price in the selected market's currency. |
| `mileageMax` | integer | no |  | Maximum mileage in kilometres. |
| `fuelType` | string | no |  | Fuel type filter. 'hybrid' matches all hybrid and plug-in hybrid listings. |
| `transmission` | string | no |  | Transmission type filter. |
| `country` | string | no | de | Market to search. 'all' loops the 8 HTML markets plus Switzerland. '.com' is URL-only and is not part of 'all'. |

38 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "make": "BMW",
  "maxItems": 25,
  "mode": "searchCars",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `id` | ID |
| `title` | Title |
| `make` | Make |
| `model` | Model |
| `year` | Year |
| `priceEur` | Price (EUR) |
| `priceAmount` | Price |
| `priceCurrency` | Currency |
| `mileageKm` | Mileage (km) |
| `fuelType` | Fuel |
| `transmission` | Transmission |
| `sellerName` | Seller |
| `sellerType` | Seller type |
| `city` | City |
| `countryCode` | Country |
| `listingUrl` | Listing URL |
| `createdAt` | Created |
| `source` | Source |

The full dataset has 163 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `listingUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/autoscout24-car-search-across-9-european-markets.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
