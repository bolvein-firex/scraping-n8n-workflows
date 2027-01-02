# Inmuebles24 & Vivanuncios Mexico Property Scraper: free n8n workflow

A free n8n workflow that runs the [Inmuebles24 & Vivanuncios Mexico Property Scraper](https://apify.com/crawlyth-forge/mexico-real-estate-scraper) Apify Actor and returns `source`, `operation`, `priceAmount`, `priceCurrency`, `bedrooms` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Inmuebles24 & vivanuncios mexico property scraper
- Platform: Inmuebles24
- Workflow file: [workflows/inmuebles24-and-vivanuncios-mexico-property-scraper.json](../workflows/inmuebles24-and-vivanuncios-mexico-property-scraper.json) (import link: `https://scraperfinder.com/n8n/inmuebles24-and-vivanuncios-mexico-property-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/inmuebles24-and-vivanuncios-mexico-property-scraper/
- Actor: https://apify.com/crawlyth-forge/mexico-real-estate-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/inmuebles24-and-vivanuncios-mexico-property-scraper/

## What it does

Search Inmuebles24 and Vivanuncios by state, city, operation and filters, or paste search and listing URLs. Get price and currency, areas, rooms, coordinates, photos, agency and development data, cross-portal de-duplication, and an agency directory.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | Search by filters, resolve pasted search URLs, resolve pasted listing URLs, or collect agencies. |
| `source` | string | no | vivanuncios | Which portal to search. Inmuebles24 and Vivanuncios share one schema and are de-duplicated across portals by default. |
| `state` | string | no | ciudad-de-mexico | Mexican state. City below narrows it further. |
| `city` | string | no |  | Curated city key, e.g. guadalajara, monterrey, cancun, queretaro, puebla, tijuana, merida, leon, cuernavaca, morelia. |
| `operation` | string | no | sale | Sale, rent or transfer (traspaso). |
| `propertyType` | string | no | all | Property category. Developments include pre-sale projects. |
| `minPrice` | integer | no |  | Lower bound in the currency below. Leave empty for no minimum. |
| `maxPrice` | integer | no |  | Upper bound in the currency below. Leave empty for no maximum. |
| `currency` | string | no | any | Price currency. Any keeps both MXN and USD listings; choose MXN or USD to restrict and to send the price range to the portal. |
| `bedroomsMin` | integer | no | 0 | 0 means no minimum. |
| `bathroomsMin` | integer | no | 0 | 0 means no minimum. |
| `parkingMin` | integer | no | 0 | 0 means no minimum. |

16 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "propertyType": "apartment",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.13:

| Field | Label |
|---|---|
| `source` | Source |
| `listingId` | Listing Id |
| `operation` | Operation |
| `propertyType` | Property Type |
| `priceAmount` | Price Amount |
| `priceCurrency` | Price Currency |
| `bedrooms` | Bedrooms |
| `bathrooms` | Bathrooms |
| `builtAreaM2` | Built Area M2 |
| `colonia` | Colonia |
| `city` | City |
| `state` | State |
| `agencyName` | Agency Name |
| `url` | Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/inmuebles24-and-vivanuncios-mexico-property-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
