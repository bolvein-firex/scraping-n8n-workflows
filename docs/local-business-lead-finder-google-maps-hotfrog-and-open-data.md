# Local Business Lead Finder: Google Maps, Hotfrog & Open Data: free n8n workflow

A free n8n workflow that runs the [Local Business Lead Finder: Google Maps, Hotfrog & Open Data](https://apify.com/dataspryva/google-maps-business-lead-and-email-finder) Apify Actor and returns `name`, `googleBusinessCategories`, `phoneNumber`, `email`, `reviewScore` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google Maps leads with emails
- Platform: Google Maps
- Workflow file: [workflows/local-business-lead-finder-google-maps-hotfrog-and-open-data.json](../workflows/local-business-lead-finder-google-maps-hotfrog-and-open-data.json) (import link: `https://scraperfinder.com/n8n/local-business-lead-finder-google-maps-hotfrog-and-open-data.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/local-business-lead-finder-google-maps-hotfrog-and-open-data/
- Actor: https://apify.com/dataspryva/google-maps-business-lead-and-email-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/local-business-lead-finder-google-maps-hotfrog-and-open-data/

## Watch the Short

- [Watch the Short](https://www.youtube.com/shorts/ofD2844kDPQ)

## What it does

Find local business leads on Google Maps, Hotfrog, GelbeSeiten and OpenStreetMap with ready dentist, clinic and orthodontist presets. Get address, phone, website, rating and coordinates plus emails, extra phones and social links from each website.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | searchPlaces | Search Google Maps, look up specific places, or enrich a list of websites you already have. |
| `source` | string | no | auto | Search Google Maps, the Hotfrog business directory, the German GelbeSeiten directory or OpenStreetMap. |
| `searchQueries` | array | no |  | Natural-language searches such as 'coffee shops in Austin TX'. Include the place in each phrase, or use the location field below. |
| `locationQuery` | string | no |  | Shared location added to every search, for example 'Austin, TX, USA'. Required for Hotfrog and GelbeSeiten search mode; the legacy 'location' key is accepted. |
| `category` | string | no | bakery | Business category such as bakery, dentist or plumber. Used when search phrases, keyword and businessType are empty. |
| `keyword` | string | no |  | Custom search term such as 'boutique coffee' or 'pet grooming'. Takes priority over businessType and category. |
| `businessType` | string | no | none | Ready-made healthcare business preset. Takes priority over category; choose Custom to use your own term in keyword. |
| `state` | string | no | All | US state for the search. Choose 'All' for nationwide. Ignored for non-US countries. |
| `country` | string | no | US | Country for the search. Other countries can be named directly in a search phrase. |
| `websites` | array | no |  | Websites to read for contact details, one per line. Bare domains such as example.com are accepted. |
| `placeUrls` | array | no |  | Google Maps place links copied from the address bar or a previous export. |
| `placeIds` | array | no |  | Canonical Google Place IDs starting with 'ChIJ'. |

12 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "searchPlaces",
  "searchQueries": [
    "restaurants in New York, NY"
  ],
  "max_results": 20,
  "extractEmails": true,
  "onlySaveResults": "onlyWithContacts"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `max_results` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `name` | Business |
| `googleBusinessCategories` | Categories |
| `street` | Street |
| `city` | City |
| `state` | State / region |
| `zip` | Postal code |
| `country` | Country |
| `countryCode` | Country code |
| `phoneNumber` | Phone |
| `url` | Website |
| `email` | Email |
| `emails` | Emails |
| `reviewScore` | Rating |
| `reviewsNumber` | Reviews |
| `placeId` | Place ID |
| `featureId` | Feature ID |
| `googleMapsUrl` | Google Maps |
| `priceLevel` | Price level |
| `plusCode` | Plus Code |
| `location` | Coordinates |
| `facebook` | Facebook |
| `instagram` | Instagram |
| `linkedin` | LinkedIn |
| `twitter` | X / Twitter |
| `youtube` | YouTube |
| `tiktok` | TikTok |
| `websitePhones` | Website phones |
| `contactPageUrl` | Contact page |
| `websitePagesCrawled` | Website pages crawled |
| `emailsMxValid` | MX-valid emails |
| `emailProvenance` | Email sources |
| `pinterest` | Pinterest |
| `threads` | Threads |
| `whatsapp` | WhatsApp |
| `telegram` | Telegram |
| `websiteType` | Website type |
| `source` | Source |
| `businessType` | Business type |
| `address` | Address |
| `cid` | CID |
| `latitude` | Latitude |
| `longitude` | Longitude |
| `description` | Description |
| `openingHours` | Opening hours |

The full dataset has 3 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `placeId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/local-business-lead-finder-google-maps-hotfrog-and-open-data.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
