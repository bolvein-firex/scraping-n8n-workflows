# US Gas Price Tracker by State & Metro: free n8n workflow

A free n8n workflow that runs the [US Gas Price Tracker by State & Metro](https://apify.com/dataspryva/us-gas-price-tracker-by-state-and-metro) Apify Actor and returns `scope`, `state`, `metro`, `regular`, `priceDate` and more as clean, deduped rows for Google Sheets or your next node.

- Job: US gas price
- Platform: US
- Workflow file: [workflows/us-gas-price-tracker-by-state-and-metro.json](../workflows/us-gas-price-tracker-by-state-and-metro.json) (import link: `https://scraperfinder.com/n8n/us-gas-price-tracker-by-state-and-metro.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/us-gas-price-tracker-by-state-and-metro/
- Actor: https://apify.com/dataspryva/us-gas-price-tracker-by-state-and-metro
- Agent skill for the same Actor: https://scraperfinder.com/skills/us-gas-price-tracker-by-state-and-metro/

## Watch the Short

- [Your delivery budget needs current gas prices](https://www.youtube.com/shorts/vk5zArCYqg0)

## What it does

Daily US fuel prices for regular, mid-grade, premium, diesel, and E85 at the national, state, and metro level, with yesterday/week/month/year-ago history, derived price changes, filters, and pagination.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | state | National average = one US record. State averages = 50 states + DC. Metro/county averages = every metro area AAA lists on the pages of the states you choose. |
| `states` | array | no | [] | Two-letter codes (NY, CA, TX) or state names (New York). Leave empty for all 50 states + DC. In metro mode this decides which state pages are read. |
| `fuelTypes` | array | no | ["regular","midGrade","premium","diesel","e85"] | Which grades to keep in each record. E85 is published only for the national average, so a state/metro record has no E85 field. |
| `minPrice` | number | no |  | Drop records whose primary fuel is cheaper than this. Records without that grade are kept, because the source has no price to compare. |
| `maxPrice` | number | no |  | Drop records whose primary fuel is more expensive than this. Records without that grade are kept, because the source has no price to compare. |
| `primaryFuelType` | string | no | regular | The grade that minPrice, maxPrice, sortBy, and the derived change fields use. E85 is available on the national average only. |
| `metroNameFilter` | array | no | [] | Case-insensitive substrings, e.g. New York or Los Angeles. Only used in metro mode; leave empty for every metro. |
| `includeHistory` | boolean | no | true | Add yesterday, week-ago, month-ago, and year-ago averages. In state mode this reads each selected state's page, so it takes one politely spaced request per state; in metro and… |
| `includeChangeMetrics` | boolean | no | true | When history is available, add changeFromYesterday, changeFromWeekAgo, changeFromMonthAgo, and changeFromYearAgo in cents for the primary fuel. |
| `sortBy` | string | no | state_asc | How the matching records are ordered before pagination. Price sorts put records without the primary fuel at the end. |
| `maxItems` | integer | no | 500 | The page size: the maximum number of records this run returns. Use startIndex to read the next page. |
| `startIndex` | integer | no | 0 | How many matching records to skip before this page. 0 starts at the beginning; combine with maxItems to page through a large result set. |

Starter input (edit it in **Configure input**):

```json
{
  "includeHistory": false,
  "mode": "state",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `scope` | Scope |
| `state` | State |
| `metro` | Metro |
| `regular` | Regular |
| `midGrade` | Mid Grade |
| `premium` | Premium |
| `diesel` | Diesel |
| `e85` | E85 |
| `priceDate` | Price Date |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/us-gas-price-tracker-by-state-and-metro.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
