# StockTwits & Xueqiu Stock Sentiment and Trending Tickers: free n8n workflow

A free n8n workflow that runs the [StockTwits & Xueqiu Stock Sentiment and Trending Tickers](https://apify.com/dataspryva/stocktwits-ticker-sentiment-and-trending-symbol) Apify Actor and returns `source`, `symbol`, `stockName`, `title`, `price` and more as clean, deduped rows for Google Sheets or your next node.

- Job: StockTwits & xueqiu stock sentiment and trending tickers
- Platform: StockTwits
- Workflow file: [workflows/stocktwits-ticker-sentiment-and-trending-symbol-feed.json](../workflows/stocktwits-ticker-sentiment-and-trending-symbol-feed.json) (import link: `https://scraperfinder.com/n8n/stocktwits-ticker-sentiment-and-trending-symbol-feed.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/stocktwits-ticker-sentiment-and-trending-symbol-feed/
- Actor: https://apify.com/dataspryva/stocktwits-ticker-sentiment-and-trending-symbol
- Agent skill for the same Actor: https://scraperfinder.com/skills/stocktwits-ticker-sentiment-and-trending-symbol-feed/

## Watch the Short

- [See ticker sentiment before your Friday sheet](https://www.youtube.com/shorts/Xv7gw9VMcEc)

## What it does

Scrape StockTwits messages, sentiment history and trending symbols, plus Xueqiu, East Money, 10jqka, Finviz and Yahoo Finance hot lists, quotes, K-lines, discussions and news. No login.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | symbolMessages | What to fetch. Legacy aliases trendingMessages, symbolSearch, hotStocks and byStock are accepted for saved tasks. |
| `source` | string | no | stocktwits | Which platform to read. StockTwits is the default; Xueqiu and East Money cover China A-share/HK/US data, 10jqka adds Chinese hot-stock analysis, Finviz covers the US screener/news… |
| `symbols` | array | no | ["AAPL"] | Tickers or stock codes for symbol modes. StockTwits: AAPL, TSLA, BTC.X, BRK.B, SHOP.TSX, $cashtags or StockTwits symbol URLs. |
| `hotListType` | string | no | 10 | Which Xueqiu hot-stock ranking board to fetch. |
| `hotPeriod` | string | no | hour | Hourly or daily hot-stock ranking from 10jqka. |
| `marketRank` | string | no | allA | Which East Money market board to rank for movers. |
| `rankSort` | string | no | changePct | Field to rank movers by. Finviz supports changePct, volume, marketCap and peRatio; other values apply to East Money. Unsupported values fall back to changePct on Finviz. |
| `rankDirection` | string | no | desc | Top (highest first) or bottom (lowest first) of the chosen metric. |
| `usernames` | array | no | [] | StockTwits usernames without @, or profile URLs, e.g. KirRoyalTrader, `https://stocktwits.com/Fibonaccino.` |
| `searchQueries` | array | no | [] | Keywords for search mode: company names, tickers or trader names on StockTwits; Chinese keywords for Xueqiu stocks/discussions and East Money news; tickers for Finviz ticker news. |
| `searchType` | string | no | all | What to return from each query. |
| `streamFilter` | string | no | all | All = newest first, Top = StockTwits ranking, Trending = curated high-engagement posts for the ticker (up to 100). |

20 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "symbolMessages"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `symbol` | Symbol |
| `stockName` | Stock Name |
| `title` | Title |
| `sentiment` | Sentiment |
| `price` | Price |
| `changePct` | Change Pct |
| `body` | Body |
| `username` | Username |
| `rank` | Rank |
| `createdAt` | Created At |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/stocktwits-ticker-sentiment-and-trending-symbol-feed.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
