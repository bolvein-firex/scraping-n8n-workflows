# Google Finance Quotes, Analyst & Earnings Data: free n8n workflow

A free n8n workflow that runs the [Google Finance Quotes, Analyst & Earnings Data](https://apify.com/xyrelith-data/google-finance-scraper) Apify Actor and returns `listName`, `symbol`, `name`, `price`, `priceTargetAverage` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google finance quotes, analyst
- Platform: Google
- Workflow file: [workflows/google-finance-quotes-analyst-and-earnings-data.json](../workflows/google-finance-quotes-analyst-and-earnings-data.json) (import link: `https://scraperfinder.com/n8n/google-finance-quotes-analyst-and-earnings-data.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-finance-quotes-analyst-and-earnings-data/
- Actor: https://apify.com/xyrelith-data/google-finance-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-finance-quotes-analyst-and-earnings-data/

## What it does

Collect Google Finance quotes for stocks, ETFs, indexes, FX and crypto, or discover market movers and lists. Each quote bundles key stats, company profile, analyst ratings and price targets, latest earnings actual-versus-estimate, a quarterly income statement and news.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | quotes | quotes fetches per-instrument pages; markets reads the Google Finance markets home lists. |
| `symbols` | array | no | ["AAPL:NASDAQ"] | Exchange-qualified symbols such as AAPL:NASDAQ, 7203:TYO, .INX:INDEXSP, EUR-USD or BTC-USD. Quote URLs are accepted too. Bare tickers use the default exchange below. |
| `defaultExchange` | string | no | NASDAQ | Exchange appended when a symbol has no SYMBOL:EXCHANGE suffix. Ignored for currency and crypto pairs. |
| `language` | string | no | en | Google Finance interface and news language. Data values stay numeric and in the instrument's own currency. |
| `marketLists` | array | no | ["mostActive"] | One or more of: mostActive, gainers, losers, indexes, currencies, crypto, futures, all. Unknown values are ignored. |
| `maxItems` | integer | no | 100 | Hard cap on records pushed, including error records. |
| `includeAfterHours` | boolean | no | true | Keep Google's extended-hours price, change and timestamp when available. |
| `includeProfile` | boolean | no | true | Keep description, CEO, founding date, headquarters, sector, industry and website. |
| `includeAnalystView` | boolean | no | true | Keep consensus, buy/hold/sell counts, price targets and recent analyst actions. |
| `includeEarnings` | boolean | no | true | Keep the latest reported EPS and revenue actual-versus-estimate plus the reported-quarter history. |
| `includeIncomeStatement` | boolean | no | true | Keep quarterly revenue, costs, operating income, EBITDA, net income, margins, EPS and tax rate. |
| `includeNews` | boolean | no | true | Keep recent instrument news stories with headline, source, age and URL. |

4 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "quotes"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.4:

| Field | Label |
|---|---|
| `listName` | List |
| `symbol` | Symbol |
| `name` | Name |
| `exchange` | Exchange |
| `currency` | Currency |
| `price` | Price |
| `changePercent` | % Change |
| `marketStatus` | Market |
| `marketCap` | Market cap |
| `peRatio` | P/E |
| `eps` | EPS |
| `dividendYield` | Dividend yield % |
| `analystConsensus` | Consensus |
| `analystCount` | Analysts |
| `priceTargetAverage` | Avg target |
| `latestEarnings` | Latest earnings |
| `newsCount` | News |
| `url` | URL |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-finance-quotes-analyst-and-earnings-data.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
