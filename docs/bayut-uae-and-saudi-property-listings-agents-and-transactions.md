# Bayut UAE & Saudi Property Listings, Agents & Transactions: free n8n workflow

A free n8n workflow that runs the [Bayut UAE & Saudi Property Listings, Agents & Transactions](https://apify.com/crawlyth-forge/bayut-property-listings-agents) Apify Actor and returns `externalID`, `market`, `purpose`, `title`, `price` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Bayut UAE
- Platform: Bayut
- Workflow file: [workflows/bayut-uae-and-saudi-property-listings-agents-and-transactions.json](../workflows/bayut-uae-and-saudi-property-listings-agents-and-transactions.json) (import link: `https://scraperfinder.com/n8n/bayut-uae-and-saudi-property-listings-agents-and-transactions.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/bayut-uae-and-saudi-property-listings-agents-and-transactions/
- Actor: https://apify.com/crawlyth-forge/bayut-property-listings-agents
- Agent skill for the same Actor: https://scraperfinder.com/skills/bayut-uae-and-saudi-property-listings-agents-and-transactions/

## What it does

Collect Bayut property listings for sale and rent across the UAE and Saudi Arabia, with prices, specs, locations, photos, agent and agency contacts, plus agent and agency profiles and Dubai Land Department transaction and rent records.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | Search property listings, look up listing details, collect agent or agency profiles, pull Dubai Land Department transaction or rent records, or auto-route a list of Bayut URLs. |
| `market` | string | no | uae | United Arab Emirates (bayut.com) or Saudi Arabia (bayut.sa). Dubai transaction records come from the Dubai Land Department and are always UAE. |
| `language` | string | no | en | Language for titles, location names and amenities. English covers both markets; Arabic is available for Saudi Arabia and from the Arabic fields of UAE listings. |
| `purpose` | string | no | for-sale | Property purpose for search and profile-listing modes. |
| `locations` | array | no |  | City, community or building names (for example Dubai Marina), Bayut location slugs (for example /dubai/dubai-marina) or Bayut location IDs. |
| `searchQuery` | string | no |  | Optional free-text search across listing titles, reference numbers and listing IDs. |
| `searchUrls` | array | no |  | Optional Bayut for-sale or to-rent search URLs. Their purpose, property type, community and filters are used. Combine with the filters below; explicit filters win. |
| `propertyTypes` | array | no |  | Leave empty for all types. UAE and Saudi Arabia use different slugs for land; the actor maps them automatically. |
| `priceMin` | integer | no |  | Minimum asking price in the market currency (AED or SAR). |
| `priceMax` | integer | no |  | Maximum asking price in the market currency (AED or SAR). |
| `bedsMin` | integer | no |  | Minimum number of bedrooms. Use 0 for studios. |
| `bedsMax` | integer | no |  | Maximum number of bedrooms. |

33 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "locations": [
    "Dubai"
  ],
  "maxItems": 25,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.6:

| Field | Label |
|---|---|
| `externalID` | External ID |
| `market` | Market |
| `purpose` | Purpose |
| `title` | Title |
| `price` | Price |
| `currency` | Currency |
| `propertyType` | Property Type |
| `bedrooms` | Bedrooms |
| `bathrooms` | Bathrooms |
| `areaSqm` | Area Sqm |
| `location.city` | Location.city |
| `agent.name` | Agent.name |
| `agency.name` | Agency.name |
| `url` | Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/bayut-uae-and-saudi-property-listings-agents-and-transactions.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
