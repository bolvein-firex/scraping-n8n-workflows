# CommercialRealEstate.com.au Sold, Lease Listing Finder: free n8n workflow

A free n8n workflow that runs the [CommercialRealEstate.com.au Sold, Lease Listing Finder](https://apify.com/crawlyth-forge/commercialrealestate-com-au-sold-lease-listing) Apify Actor and returns `displayableAddress`, `suburb`, `state`, `price`, `mainCategory` and more as clean, deduped rows for Google Sheets or your next node.

- Job: CommercialRealEstate.com.au sold, lease listing
- Platform: CommercialRealEstate.com.au
- Workflow file: [workflows/commercialrealestate-com-au-sold-lease-listing-finder.json](../workflows/commercialrealestate-com-au-sold-lease-listing-finder.json) (import link: `https://scraperfinder.com/n8n/commercialrealestate-com-au-sold-lease-listing-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/commercialrealestate-com-au-sold-lease-listing-finder/
- Actor: https://apify.com/crawlyth-forge/commercialrealestate-com-au-sold-lease-listing
- Agent skill for the same Actor: https://scraperfinder.com/skills/commercialrealestate-com-au-sold-lease-listing-finder/

## What it does

Search Australian commercial property listings by state and category across for-sale, for-lease, sold and business-for-sale, with price, address, agency and GPS details per listing.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | Choose how to find listings: build a search from filters, or provide specific URLs. |
| `listingMode` | string | no | sold | Which type of listings to scrape (used in Search mode). |
| `states` | array | no |  | Limit results to one or more Australian states/territories (used in Search mode). Leave empty for all of Australia. |
| `propertyType` | string | no |  | Filter by commercial property category (used in Search mode; business listings use their own categories and ignore this). Leave empty for all types. |
| `locationSlug` | string | no |  | Specific location slug from a CRE URL, e.g. 'sydney-nsw', 'melbourne-vic-3000', or 'brisbane-qld'. Overrides States filter. |
| `keyword` | string | no |  | Keyword to search for in listing titles and descriptions, e.g. 'warehouse', 'childcare', 'petrol station'. |
| `startUrls` | array | no |  | List of commercialrealestate.com.au search-result or individual property URLs to scrape (used in Start URLs mode). |
| `maxItems` | integer | no | 20 | Maximum number of listings to return. Results are fetched 20 per page and pagination is followed automatically, up to the site’s 10,000-listing limit per search. |
| `proxyConfiguration` | object | no |  | Optional custom proxy. Leave empty: the actor uses direct requests and switches to an Australian residential Apify proxy automatically only when the site blocks a listing type… |

Starter input (edit it in **Configure input**):

```json
{
  "states": [
    "NSW"
  ],
  "startUrls": [
    {
      "url": "https://www.commercialrealestate.com.au/sold/nsw/offices/"
    }
  ],
  "maxItems": 25,
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `displayableAddress` | Displayable Address |
| `suburb` | Suburb |
| `state` | State |
| `price` | Price |
| `saleType` | Sale Type |
| `mainCategory` | Main Category |
| `areaDisplay` | Area Display |
| `agencyName` | Agency Name |
| `url` | Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/commercialrealestate-com-au-sold-lease-listing-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
