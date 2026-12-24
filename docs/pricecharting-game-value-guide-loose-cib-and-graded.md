# PriceCharting Collector Value Guide: Games, Cards & Comics: free n8n workflow

A free n8n workflow that runs the [PriceCharting Collector Value Guide: Games, Cards & Comics](https://apify.com/nimbryxo-studio/pricecharting-game-value-guide-loose-cib) Apify Actor and returns `title`, `consoleName`, `loosePrice`, `cibPrice`, `newPrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: PriceCharting collector value guide
- Platform: PriceCharting
- Workflow file: [workflows/pricecharting-game-value-guide-loose-cib-and-graded.json](../workflows/pricecharting-game-value-guide-loose-cib-and-graded.json) (import link: `https://scraperfinder.com/n8n/pricecharting-game-value-guide-loose-cib-and-graded.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/pricecharting-game-value-guide-loose-cib-and-graded/
- Actor: https://apify.com/nimbryxo-studio/pricecharting-game-value-guide-loose-cib
- Agent skill for the same Actor: https://scraperfinder.com/skills/pricecharting-game-value-guide-loose-cib-and-graded/

## Watch the Short

- [Check game prices by condition in one sheet](https://www.youtube.com/shorts/BpVfCFRMgDc)

## What it does

Search, browse consoles or sets, or look up products by URL or ID across video games, trading cards, comics, coins, Funko Pop and LEGO. Get every condition and grade, price changes, sales volume, variants, monthly history and recent sales in USD.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchGames | What to scrape. |
| `query` | string | no | Super Mario | Product name, set or keyword to search (search mode). |
| `console` | string | no |  | Filter search results to one console, or choose the console/set to browse. Leave empty to search all consoles. |
| `consoleSlug` | string | no |  | Any PriceCharting console/set slug or URL, including card, comic, coin, Funko and LEGO sets (for example pokemon-base-set). Overrides the Console or set field. |
| `gameUrl` | string | no |  | One product page URL or numeric product ID (product mode). Example: `https://www.pricecharting.com/game/nintendo-64/super-mario-64` |
| `productIds` | array | no |  | More product page URLs or numeric IDs, one per line (product mode). |
| `maxItems` | integer | no | 20 | Maximum records to return. Search mode is capped at 100 by PriceCharting; console mode follows all pages. |
| `category` | string | no | all | Narrow search results to one collectible category. |
| `region` | string | no | all | Narrow search results to a release region. |
| `excludeVariants` | boolean | no | false | Skip variants such as Player's Choice, Not for Resale and reprints. |
| `searchSortBy` | string | no | popularity | Order of search results. |
| `excludeHardware` | boolean | no | false | Skip consoles, controllers and other hardware when browsing a console or set. |

11 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "searchGames"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `title` | Title |
| `consoleName` | Console Name |
| `category` | Category |
| `loosePrice` | Loose Price |
| `cibPrice` | Cib Price |
| `newPrice` | New Price |
| `gradedPrice` | Graded Price |
| `gameUrl` | Game Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/pricecharting-game-value-guide-loose-cib-and-graded.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
