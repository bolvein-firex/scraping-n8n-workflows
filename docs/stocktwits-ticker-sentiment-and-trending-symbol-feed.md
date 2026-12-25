# StockTwits & Xueqiu Stock Sentiment and Trending Tickers: free n8n workflow

A free n8n workflow that runs the [StockTwits & Xueqiu Stock Sentiment and Trending Tickers](https://apify.com/dataspryva/stocktwits-ticker-sentiment-and-trending-symbol) Apify Actor and returns `symbol`, `title`, `sentimentScore`, `priceLast`, `pricePercentChange` and more as clean, deduped rows for Google Sheets or your next node.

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
| `mode` | string | yes | symbolMessages | What to fetch from StockTwits. |
| `symbols` | array | no | ["AAPL"] | Tickers to fetch, e.g. AAPL, TSLA, BTC.X, BRK.B, SHOP.TSX. Accepts $cashtags and StockTwits symbol URLs. Use .X for crypto. |
| `usernames` | array | no | [] | StockTwits usernames without @, or profile URLs, e.g. KirRoyalTrader, `https://stocktwits.com/Fibonaccino.` |
| `searchQueries` | array | no | [] | Company names, tickers, or trader names to search for, e.g. tesla, apple, TraderLion. |
| `searchType` | string | no | all | What to return from each query. |
| `streamFilter` | string | no | all | All = newest first, Top = StockTwits ranking, Trending = curated high-engagement posts for the ticker (up to 100). |
| `contentFilter` | string | no | all | Keep only messages with this attachment. Videos are rare; All keeps every message. |
| `sentimentFilter` | string | no | any | Keep posts by the author's self-tagged sentiment. Most posts are untagged; Any keeps all. |
| `onlyPriceTargets` | boolean | no | false | Keep only messages where the author attached a StockTwits price prediction (price target). |
| `feedType` | string | no | trending | Trending = market-wide trending posts; Suggested = posts from StockTwits' curated suggested traders; All = public market-wide firehose (deep, chronological). |
| `trendingAssetClass` | string | no | all | Which trending instruments to keep. All includes stocks, ETFs, crypto, ADRs, commodities, and other classes. |
| `sentimentRange` | string | no | now | Now = current sentiment across 15m, 24h, now, 1D–ALL. Other values return the daily/intraday history for that window. |

7 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "symbolMessages"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `symbol` | Symbol |
| `title` | Title |
| `sentiment` | Sentiment |
| `sentimentScore` | Sentiment Score |
| `priceLast` | Price Last |
| `pricePercentChange` | Price Percent Change |
| `body` | Body |
| `username` | Username |
| `rank` | Rank |
| `createdAt` | Created At |
| `stocktwitsUrl` | Stocktwits Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/stocktwits-ticker-sentiment-and-trending-symbol-feed.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
