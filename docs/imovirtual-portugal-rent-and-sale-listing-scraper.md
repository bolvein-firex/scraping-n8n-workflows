# Imovirtual Portugal Rent & Sale Listing Scraper: free n8n workflow

A free n8n workflow that runs the [Imovirtual Portugal Rent & Sale Listing Scraper](https://apify.com/crawlyth-forge/imovirtual-portugal-rent-and-sale-listing-scraper) Apify Actor and returns `title`, `price`, `area`, `bedrooms`, `typology` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Imovirtual portugal rent scraper
- Platform: Imovirtual
- Workflow file: [workflows/imovirtual-portugal-rent-and-sale-listing-scraper.json](../workflows/imovirtual-portugal-rent-and-sale-listing-scraper.json) (import link: `https://scraperfinder.com/n8n/imovirtual-portugal-rent-and-sale-listing-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/imovirtual-portugal-rent-and-sale-listing-scraper/
- Actor: https://apify.com/crawlyth-forge/imovirtual-portugal-rent-and-sale-listing-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/imovirtual-portugal-rent-and-sale-listing-scraper/

## What it does

Scrape Imovirtual rent and sale listings across Portugal: apartments, houses, land, garages, commercial space, offices, warehouses, rooms and developments, filtered by location, price, area, typology and features, with photos and agency details.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | forRent | How to find listings. Browse rent or sale listings, search by keyword, or paste Imovirtual URLs. |
| `propertyType` | string | no | apartment | Property category. Any type searches every category one by one. |
| `transactionType` | string | no | rent | Rent or sale for mode=search. The For rent and For sale modes set this automatically. |
| `location` | string | no | Lisboa | City, district, council or parish. Examples: Lisboa, Porto, Faro, lisboa/sintra, lisboa/lisboa/benfica. Leave empty for all Portugal. |
| `searchQuery` | string | no |  | Optional words to find in listing descriptions, e.g. piscina, varanda, garagem. Also used by mode=search. |
| `minPrice` | integer | no |  | Minimum monthly rent or total sale price in euros. |
| `maxPrice` | integer | no |  | Maximum monthly rent or total sale price in euros. |
| `minArea` | integer | no |  | Minimum usable floor area in square metres. |
| `maxArea` | integer | no |  | Maximum usable floor area in square metres. |
| `rooms` | array | no | [] | One or more Portuguese typologies: T0 is a studio, T3 has three bedrooms. Matches any selected value. |
| `extras` | array | no | [] | Only return listings with any of these features. |
| `privateOwnerOnly` | boolean | no | false | Skip agency listings and keep only properties posted by private owners. |

9 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "forRent",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `title` | Title |
| `price` | Price |
| `currency` | Currency |
| `area` | Area |
| `bedrooms` | Bedrooms |
| `typology` | Typology |
| `rooms` | Rooms |
| `propertyType` | Property Type |
| `transactionType` | Transaction Type |
| `city` | City |
| `parish` | Parish |
| `agencyName` | Agency Name |
| `dateCreated` | Date Created |
| `listingUrl` | Listing Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `listingUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/imovirtual-portugal-rent-and-sale-listing-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
