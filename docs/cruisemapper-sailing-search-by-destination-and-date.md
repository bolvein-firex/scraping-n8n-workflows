# CruiseMapper Sailing Search by Destination & Date: free n8n workflow

A free n8n workflow that runs the [CruiseMapper Sailing Search by Destination & Date](https://apify.com/dataspryva/cruisemapper-sailing-search-by-destination) Apify Actor and returns `departureDate`, `departureDateText`, `daysUntilDeparture`, `shipName`, `priceFrom` and more as clean, deduped rows for Google Sheets or your next node.

- Job: CruiseMapper sailing search
- Platform: CruiseMapper
- Workflow file: [workflows/cruisemapper-sailing-search-by-destination-and-date.json](../workflows/cruisemapper-sailing-search-by-destination-and-date.json) (import link: `https://scraperfinder.com/n8n/cruisemapper-sailing-search-by-destination-and-date.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/cruisemapper-sailing-search-by-destination-and-date/
- Actor: https://apify.com/dataspryva/cruisemapper-sailing-search-by-destination
- Agent skill for the same Actor: https://scraperfinder.com/skills/cruisemapper-sailing-search-by-destination-and-date/

## Watch the Short

- [Compare cruise prices in one sailing sheet](https://www.youtube.com/shorts/0AYPItXppgI)

## What it does

Search CruiseMapper cruise sailings by destination, ship, cruise line, departure port, length, and date, with route, duration, and starting price per sailing.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `departureFrom` | string | no |  | Earliest cruise departure date (`YYYY-MM-DD`). Cruises before this date are dropped. Optional. |
| `endDate` | string | no |  | Latest cruise departure date (`YYYY-MM-DD`). Cruises after this date are dropped (filtered after fetch). Optional. |
| `cruiseLength` | string | no | any | Trip duration in nights. |
| `destination` | string | no | any | Cruise destination region (matches CruiseMapper's port-region taxonomy). |
| `cruiseType` | string | no | any | Cruise theme / category (e.g. transatlantic, christmas, food-wine). |
| `shipName` | string | no |  | Filter by ship name (substring match, e.g. `Symphony of the Seas`). |
| `cruiseLine` | string | no |  | Filter by cruise line (e.g. `Royal Caribbean`, `Carnival`). |
| `departurePort` | string | no |  | Filter by embarkation port (e.g. `Miami`, `Barcelona`). |
| `portOfCall` | string | no |  | Filter by intermediate port-of-call (e.g. `Cozumel`). |
| `maxPrice` | integer | no | 10000 | Drop cruises whose starting price exceeds this amount (USD). Default = 10000. |
| `minPrice` | integer | no | 0 | Drop cruises whose starting price is below this amount (USD). Unpriced sailings are dropped when this is above 0. Default = 0. |
| `maxResults` | integer | no | 50 | Hard cap on cruises emitted across all pages. |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxPrice": 100000,
  "maxResults": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxResults` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `departureDate` | Date |
| `departureDateText` | Date (text) |
| `daysUntilDeparture` | Days away |
| `shipName` | Ship |
| `duration` | Nights |
| `routeType` | Route |
| `title` | Title |
| `priceFrom` | Price |
| `currency` | Cur |
| `shipUrl` | Ship URL |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/cruisemapper-sailing-search-by-destination-and-date.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
