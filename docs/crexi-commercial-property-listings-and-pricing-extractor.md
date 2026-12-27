# Crexi Commercial Real Estate, Office & Coworking Listings: free n8n workflow

A free n8n workflow that runs the [Crexi Commercial Real Estate, Office & Coworking Listings](https://apify.com/dataspryva/crexi-commercial-property-listings-and-pricing) Apify Actor and returns `source`, `name`, `price`, `price_usd`, `displayMonthlyPrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Crexi commercial real estate, office
- Platform: Crexi
- Workflow file: [workflows/crexi-commercial-property-listings-and-pricing-extractor.json](../workflows/crexi-commercial-property-listings-and-pricing-extractor.json) (import link: `https://scraperfinder.com/n8n/crexi-commercial-property-listings-and-pricing-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/crexi-commercial-property-listings-and-pricing-extractor/
- Actor: https://apify.com/dataspryva/crexi-commercial-property-listings-and-pricing
- Agent skill for the same Actor: https://scraperfinder.com/skills/crexi-commercial-property-listings-and-pricing-extractor/

## Watch the Short

- [See Crexi asking prices across your buyer comps](https://www.youtube.com/shorts/Zjhi7zCDPpU)

## What it does

Search commercial property for sale, lease and auction on Crexi, office space on SquareFoot and OfficeSpace.com, and coworking offices on Coworker.com and Hubble. Get prices, cap rates, NOI, size, lease types, amenities, brokers, ratings and photos.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Which site to read. Auto detects the source from pasted URLs and otherwise uses Crexi so saved tasks keep working. |
| `mode` | string | no | auto | What to fetch. Auto uses pasted URLs when present, otherwise the selected source's default search. Search uses the filters and city/market inputs. URLs reads the pasted links. |
| `propertyUrls` | array | no | [] | Paste direct links or IDs. Crexi property/lease links, bare IDs, property-record links and Crexi search URLs; SquareFoot building URLs; Coworker.com city/country listing URLs… |
| `transactionTypes` | array | no | [] | Which Crexi marketplaces to search. Empty = for-sale listings only. |
| `searchTerms` | array | no | [] | Free-text keywords matched against listing names, descriptions and addresses (e.g. warehouse, medical office). |
| `propertyTypes` | array | no | [] | One or more commercial property categories. Empty searches every type. |
| `subtypes` | array | no | [] | Narrow to specific subtypes (e.g. Shopping Center, Medical Office, Warehouse). Note: some subtypes exist only for sale or only for lease listings. |
| `locations` | array | no | [] | US states to search, by two-letter code or full name. Each state is searched and combined. Empty searches nationwide. |
| `cities` | array | no | [] | City names. For Crexi this filters listings (e.g. Austin); for OfficeSpace.com it selects city pages (e.g. |
| `counties` | array | no | [] | County names to filter by, including the word County where Crexi uses it (e.g. Travis County). |
| `zipCodes` | array | no | [] | US ZIP codes to filter by (e.g. 78701). |
| `minPrice` | integer | no |  | Only return listings asking at least this much. Sale and auction listings only. |

29 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxProperties": 5
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | source |
| `name` | name |
| `city` | city |
| `state` | state |
| `price` | price |
| `price_usd` | price_usd |
| `property_type` | property_type |
| `transaction_type` | transaction_type |
| `displayMonthlyPrice` | displayMonthlyPrice |
| `passPrice` | passPrice |

The full dataset has 253 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `productId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/crexi-commercial-property-listings-and-pricing-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
