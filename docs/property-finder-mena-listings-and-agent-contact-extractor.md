# Property Finder MENA Listings & Brokerage Contacts: free n8n workflow

A free n8n workflow that runs the [Property Finder MENA Listings & Brokerage Contacts](https://apify.com/dataspryva/property-finder-mena-listings-and-agent-contact) Apify Actor and returns `title`, `purpose`, `price`, `priceCurrency`, `brokerPhone` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Property MENA listings
- Platform: Property Finder
- Workflow file: [workflows/property-finder-mena-listings-and-agent-contact-extractor.json](../workflows/property-finder-mena-listings-and-agent-contact-extractor.json) (import link: `https://scraperfinder.com/n8n/property-finder-mena-listings-and-agent-contact-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/property-finder-mena-listings-and-agent-contact-extractor/
- Actor: https://apify.com/dataspryva/property-finder-mena-listings-and-agent-contact
- Agent skill for the same Actor: https://scraperfinder.com/skills/property-finder-mena-listings-and-agent-contact-extractor/

## Watch the Short

- [Your Dubai listing sheet is already stale](https://www.youtube.com/shorts/ExDie33zpoE)

## What it does

Scrape Property Finder listings across the UAE, Saudi Arabia, Qatar, Bahrain and Egypt — prices, size, amenities, permits, photos, and public broker and listing contact details.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to scrape. Search listings by filters, scrape specific listing URLs, or collect agent/broker profiles. |
| `country` | string | no | ae | Market to search or the country used for bare agent/broker ids. |
| `city` | string | no | dubai | City, province or governorate to search. Choose All cities for a country-wide search. |
| `purpose` | string | no | buy | Buy, rent, or the commercial equivalents. |
| `propertyType` | string | no | any | Residential types: apartment, villa, townhouse, penthouse, duplex, compound, land, whole building, half floor. Commercial types: office, shop, warehouse, factory, showroom. |
| `bedrooms` | string | no | any | Bedroom filter for residential searches. Studio is supported for apartments and mixed-type searches. |
| `priceMin` | integer | no |  | Minimum asking price in the market's local currency (AED, SAR, QAR, BHD or EGP). |
| `priceMax` | integer | no |  | Maximum asking price in the market's local currency. |
| `furnishing` | string | no | any | Furnished or unfurnished. Leave on Any furnishing to include both. |
| `completionStatus` | string | no | any | Ready or off-plan. Applies to residential for-sale searches; ignored for rentals and commercial searches. |
| `maxItems` | integer | no | 100 | Maximum number of listings or profiles to return. |
| `includeDetails` | boolean | no | true | Open each listing page to add the full photo gallery, permit validation link, licences, floor plans and agent ratings. Turn off for a faster, lighter dataset. |

3 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "propertyType": "apartment",
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `title` | Title |
| `purpose` | Purpose |
| `price` | Price |
| `priceCurrency` | Currency |
| `propertyType` | Type |
| `bedrooms` | Beds |
| `bathrooms` | Baths |
| `city` | City |
| `community` | Community |
| `brokerName` | Brokerage |
| `brokerPhone` | Broker phone |
| `isVerified` | Verified |
| `url` | URL |

The full dataset has 23 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/property-finder-mena-listings-and-agent-contact-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
