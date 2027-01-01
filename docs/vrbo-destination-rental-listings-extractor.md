# Vrbo, Evolve, RedWeek & Airbnb Vacation Rental Listings: free n8n workflow

A free n8n workflow that runs the [Vrbo, Evolve, RedWeek & Airbnb Vacation Rental Listings](https://apify.com/nimbryxo-studio/vrbo-destination-rental-listings-extractor) Apify Actor as clean, deduped rows for Google Sheets or your next node.

- Job: Vrbo, evolve, RedWeek
- Platform: Airbnb
- Workflow file: [workflows/vrbo-destination-rental-listings-extractor.json](../workflows/vrbo-destination-rental-listings-extractor.json) (import link: `https://scraperfinder.com/n8n/vrbo-destination-rental-listings-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/vrbo-destination-rental-listings-extractor/
- Actor: https://apify.com/nimbryxo-studio/vrbo-destination-rental-listings-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/vrbo-destination-rental-listings-extractor/

## Watch the Short

- [Public rental listings, ready to compare](https://www.youtube.com/shorts/AI7QWQE1hKU)

## What it does

Search vacation rentals on Vrbo, Evolve and Airbnb by destination, dates, guests and price, plus RedWeek timeshare resort rentals and resales, with nightly prices, fees, ratings, reviews, bedrooms, amenities, photos and availability.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect: a destination search, a list of property URLs, or a list of property IDs. |
| `destination` | string | no | Orlando, FL | City, region, area or landmark to search (mode=search), e.g. 'Orlando, FL', 'Paris, France', 'Miami Beach'. |
| `storefront` | string | no | vrbo.com | Vrbo-family site to search. Partner storefronts return their local inventory, language and currency; records carry a source field. |
| `checkIn` | string | no |  | Check-in date in YYYY-MM-DD format. Blank, malformed or past dates roll forward to today + 30 days. |
| `checkOut` | string | no |  | Check-out date in YYYY-MM-DD format. Blank or before check-in means check-in + 2 days. |
| `adults` | integer | no | 2 | Number of adult guests (1-16). Affects availability and pricing. |
| `children` | integer | no | 0 | Number of child guests (0-20). Vrbo requires ages; the actor sends each child as age 10 when only a count is supplied. |
| `sortBy` | string | no | RECOMMENDED | Order of the destination search results (mode=search). |
| `minBedrooms` | integer | no | 0 | Only return properties with at least this many bedrooms (0 = no minimum). |
| `minBathrooms` | integer | no | 0 | Only return properties with at least this many bathrooms (0 = no minimum). |
| `minBeds` | integer | no | 0 | Only return properties with at least this many beds (0 = no minimum). |
| `propertyType` | string | no |  | Only return one property type (mode=search). |

19 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "byPropertyIds",
  "calendarDays": 30,
  "maxItems": 3,
  "propertyIds": [
    "4889910"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviews` = 10, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

The Actor does not publish an output schema yet. Its Output tab lists the fields: https://apify.com/nimbryxo-studio/vrbo-destination-rental-listings-extractor

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/vrbo-destination-rental-listings-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
