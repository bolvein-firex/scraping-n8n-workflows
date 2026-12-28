# Airbnb & Booking.com Business Host and Legal Contact Finder: free n8n workflow

A free n8n workflow that runs the [Airbnb & Booking.com Business Host and Legal Contact Finder](https://apify.com/crawlyth-forge/airbnb-business-host-finder) Apify Actor and returns `platform`, `businessName`, `hostName`, `city`, `businessPhone` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Airbnb & Booking.com business host and legal contact
- Platform: Airbnb
- Workflow file: [workflows/airbnb-and-booking-com-business-host-and-legal-contact-finder.json](../workflows/airbnb-and-booking-com-business-host-and-legal-contact-finder.json) (import link: `https://scraperfinder.com/n8n/airbnb-and-booking-com-business-host-and-legal-contact-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/airbnb-and-booking-com-business-host-and-legal-contact-finder/
- Actor: https://apify.com/crawlyth-forge/airbnb-business-host-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/airbnb-and-booking-com-business-host-and-legal-contact-finder/

## What it does

EU vacation-rental business hosts on Airbnb and Booking.com, with the legal company name, trade register, registration number, address, email and phone the platform discloses. Search a city or load listing URLs, then group the listings per host.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search a city, load specific listing URLs, or return one row per business host. |
| `location` | string | no | Paris | City, region or country to search, e.g. Paris, Berlin, Barcelona (mode=search). |
| `countryMarket` | string | no | FR | EU country whose Airbnb site and Booking.com locale are used. Business-host disclosures appear on EU country sites (mode=search and listingUrls). |
| `platforms` | array | no | ["airbnb","booking"] | Which platforms to search (mode=search). |
| `listingUrls` | array | no | [] | Airbnb room URLs/IDs or Booking.com property URLs. Mixing platforms is allowed (mode=listingUrls). |
| `listingIds` | array | no |  | Numeric Airbnb listing IDs. Use listing URLs for Booking.com (mode=listingUrls). |
| `checkIn` | string | no |  | Stay start date in YYYY-MM-DD format. Optional; when set, price quotes use the stay. |
| `checkOut` | string | no |  | Stay end date in YYYY-MM-DD format. Must be after check-in. |
| `adults` | integer | no | 2 | Number of adult guests (1-16). |
| `businessHostsOnly` | boolean | no | true | Keep only listings whose host is registered as a business. Turn off to include private hosts too. |
| `minListingsPerHost` | integer | no | 1 | Drop hosts with fewer listings than this in the current run. Useful in aggregate mode to find multi-property operators. |
| `maxItems` | integer | no | 20 | Maximum listing records (or business-host rows in aggregate mode) to return. |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "listingUrls",
  "platforms": [
    "airbnb"
  ],
  "listingUrls": [
    "https://www.airbnb.fr/rooms/1423687913527325454"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 0.1.7:

| Field | Label |
|---|---|
| `platform` | Platform |
| `businessName` | Business Name |
| `hostName` | Host Name |
| `city` | City |
| `businessRegistrationNumber` | Business Registration Number |
| `businessEmail` | Business Email |
| `businessPhone` | Business Phone |
| `listingCount` | Listing Count |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/airbnb-and-booking-com-business-host-and-legal-contact-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
