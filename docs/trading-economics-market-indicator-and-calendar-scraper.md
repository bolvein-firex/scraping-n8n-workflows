# Trading Economics, FRED & Scrap Metal Price Data: free n8n workflow

A free n8n workflow that runs the [Trading Economics, FRED & Scrap Metal Price Data](https://apify.com/dataspryva/trading-economics-market-indicator-and-calendar) Apify Actor and returns `source`, `name`, `indicatorName`, `metalName`, `priceValue` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Trading economics, FRED
- Platform: Trading Economics
- Workflow file: [workflows/trading-economics-market-indicator-and-calendar-scraper.json](../workflows/trading-economics-market-indicator-and-calendar-scraper.json) (import link: `https://scraperfinder.com/n8n/trading-economics-market-indicator-and-calendar-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/trading-economics-market-indicator-and-calendar-scraper/
- Actor: https://apify.com/dataspryva/trading-economics-market-indicator-and-calendar
- Agent skill for the same Actor: https://scraperfinder.com/skills/trading-economics-market-indicator-and-calendar-scraper/

## Watch the Short

- [Your crypto quote sheet can refresh](https://www.youtube.com/shorts/RkCCLYJi_8Y)

## What it does

Collect commodity, currency, bond and index quotes, economic indicators, forecasts and calendar events from Trading Economics, plus FRED mortgage, rate and inflation series and daily scrap metal prices from iScrap App.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | markets | Which surface/mode to collect. Source-specific modes are listed after the 14 Trading Economics modes; legacy mode names (getMortgageRates, topPrices, metalDetail, etc.) are… |
| `source` | string | no | tradingEconomics | Which upstream data source to query. If omitted, the source is inferred from source-specific modes (for example FRED bundles/legacy modes or iScrap modes) and pasted URLs… |
| `marketType` | string | no | commodities | (mode=markets, source=tradingEconomics) Which live market table to collect. |
| `category` | string | no |  | (mode=markets, source=tradingEconomics) Restrict the market table to one category or region. |
| `countries` | array | no | [] | One or more countries. TE country modes use the country slugs below (required for countryIndicators, countryForecast, creditRatingHistory and bondYields; optional for calendar… |
| `indicatorCategory` | string | no |  | (mode=countryIndicators, countryForecast) Restrict country indicators or forecasts to one category. |
| `rankingIndicators` | array | no | ["interest-rate"] | (mode=indicatorRanking, source=tradingEconomics) One or more indicators to rank across every country. |
| `indicatorHistoryUrls` | array | no | [] | (mode=indicatorHistory) Trading Economics indicator pages as full URLs or `country/indicator-slug`, e.g. `united-states/inflation-cpi`. |
| `marketSymbols` | array | no | [] | (mode=marketHistory) Symbols such as `CL1:COM`, `AAPL:US`, `USGG10YR:IND` or full Trading Economics market URLs. Up to 100 symbols. |
| `forecastAssetClass` | string | no | commodity | Which public forecast table to collect. |
| `searchQuery` | string | no |  | (mode=search, source=tradingEconomics) Keyword used to resolve indicators and markets, e.g. `gold`, `inflation`, `EURUSD`. Required for mode=search. |
| `historySpan` | string | no | 5y | (history modes) How far back to fetch historical series. `max` returns the full available history. |

21 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "gold",
  "historySpan": "1y",
  "maxItems": 25,
  "mode": "markets"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.2.2:

| Field | Label |
|---|---|
| `source` | Source |
| `name` | Name |
| `indicatorName` | Indicator Name |
| `metalName` | Metal Name |
| `country` | Country |
| `category` | Category |
| `last` | Last |
| `priceValue` | Price Value |
| `value` | Value |
| `changePercent` | Change Percent |
| `unit` | Unit |
| `referenceDate` | Reference Date |
| `date` | Date |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/trading-economics-market-indicator-and-calendar-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
