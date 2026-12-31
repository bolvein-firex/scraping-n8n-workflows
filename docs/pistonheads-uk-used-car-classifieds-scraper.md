# PistonHeads UK Used Car Classifieds Scraper: free n8n workflow

A free n8n workflow that runs the [PistonHeads UK Used Car Classifieds Scraper](https://apify.com/crawlyth-forge/pistonheads-uk-used-car-classifieds-scraper) Apify Actor and returns `title`, `make`, `model`, `year`, `price` and more as clean, deduped rows for Google Sheets or your next node.

- Job: PistonHeads UK used car classifieds scraper
- Platform: PistonHeads
- Workflow file: [workflows/pistonheads-uk-used-car-classifieds-scraper.json](../workflows/pistonheads-uk-used-car-classifieds-scraper.json) (import link: `https://scraperfinder.com/n8n/pistonheads-uk-used-car-classifieds-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/pistonheads-uk-used-car-classifieds-scraper/
- Actor: https://apify.com/crawlyth-forge/pistonheads-uk-used-car-classifieds-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/pistonheads-uk-used-car-classifieds-scraper/

## What it does

Search PistonHeads UK used-car classifieds by keyword, make/model or the whole catalogue, with price, year, mileage, engine, body, seller and postcode filters, real pagination, images, and full spec/MOT details for chosen listings.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search by keyword, search a make/model, browse every used car, or fetch full details for specific listing IDs. |
| `searchQuery` | string | no | ford focus | Free-text search across PistonHeads advert headlines, e.g. 'ford focus', 'bmw m3' or 'gt3 touring'. Used with mode=search. |
| `make` | string | no |  | Vehicle manufacturer, e.g. ford, bmw, porsche. Used with mode=byMakeModel. |
| `model` | string | no |  | Model name or generation phrase, e.g. focus, 3 series, 911, m3. All matching PistonHeads generations are searched. Used with mode=byMakeModel. |
| `listingIds` | array | no | [] | PistonHeads listing IDs (e.g. 21257836) or full listing URLs. Used with mode=listingDetails. |
| `minPrice` | integer | no |  | Lowest asking price to include. |
| `maxPrice` | integer | no |  | Highest asking price to include. |
| `minYear` | integer | no |  | Earliest registration year to include. |
| `maxYear` | integer | no |  | Latest registration year to include. |
| `minMileage` | integer | no |  | Lowest recorded mileage to include. |
| `maxMileage` | integer | no |  | Highest recorded mileage to include. |
| `minEngineSizeCc` | integer | no |  | Smallest engine capacity in cubic centimetres, e.g. 2000 for 2.0 litres. |

18 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `title` | Title |
| `make` | Make |
| `model` | Model |
| `year` | Year |
| `price` | Price |
| `mileage` | Mileage |
| `fuelType` | Fuel Type |
| `transmission` | Transmission |
| `sellerName` | Seller Name |
| `sellerType` | Seller Type |
| `sellerLocation` | Seller Location |
| `listedAt` | Listed At |
| `imageUrl` | Image Url |
| `listingUrl` | Listing Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `listingUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/pistonheads-uk-used-car-classifieds-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
