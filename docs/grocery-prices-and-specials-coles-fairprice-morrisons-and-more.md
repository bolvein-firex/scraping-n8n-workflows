# Grocery Prices & Specials: Coles, FairPrice, Morrisons & More: free n8n workflow

A free n8n workflow that runs the [Grocery Prices & Specials: Coles, FairPrice, Morrisons & More](https://apify.com/crawlyth-forge/coles-au-grocery-prices-specials-catalog) Apify Actor and returns `source`, `name`, `price`, `wasPrice`, `originalPrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Grocery prices
- Platform: Grocery
- Workflow file: [workflows/grocery-prices-and-specials-coles-fairprice-morrisons-and-more.json](../workflows/grocery-prices-and-specials-coles-fairprice-morrisons-and-more.json) (import link: `https://scraperfinder.com/n8n/grocery-prices-and-specials-coles-fairprice-morrisons-and-more.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/grocery-prices-and-specials-coles-fairprice-morrisons-and-more/
- Actor: https://apify.com/crawlyth-forge/coles-au-grocery-prices-specials-catalog
- Agent skill for the same Actor: https://scraperfinder.com/skills/grocery-prices-and-specials-coles-fairprice-morrisons-and-more/

## What it does

Track live grocery prices and specials from Coles, FairPrice, Morrisons, Lidl, Whole Foods and Harris Farm by keyword, category or barcode. Get shelf and unit prices, promotions, brands, ingredients and nutrition.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. Use `search`, `category`, `specials`, `detail`, `barcode` (Coles only) or `stores` (Whole Foods only). |
| `source` | string | no | auto | Which supermarket to scrape. `auto` detects the source from pasted URLs or source-specific inputs and defaults to Coles. |
| `searchQueries` | array | no | ["milk"] | Keywords to search, one listing per query. Example: milk, weet-bix, tim tam. Used by search mode (and FairPrice specials mode). |
| `categoryUrls` | array | no | [] | Category references: a full category URL, a slug path (Coles: dairy-eggs-fridge/milk; FairPrice: fp-lion; Lidl: kitchen-household; Harris Farm: fruit-veg), a Morrisons category… |
| `morrisonsCategory` | string | no | 176739 | Morrisons UK category to browse or scan for weekly deals. |
| `lidlCategory` | string | no | kitchen-household | Lidl US category slug to browse. |
| `campaign` | string | no | all | Lidl US weekly campaign for specials mode (`all` or a named campaign). |
| `wholeFoodsCategory` | string | no | produce | Whole Foods department to browse in category mode. |
| `wholeFoodsCategoryFilter` | string | no | any | Optional Whole Foods category refinement for search mode. |
| `harrisFarmCategory` | string | no | fruit-veg | Harris Farm Markets collection to browse in category mode. |
| `productUrls` | array | no | [] | Product references for detail mode: full product URLs, product slugs/handles, numeric product IDs or SKUs/ASINs (source-dependent). |
| `barcodes` | array | no | [] | EAN-13, EAN-8, UPC or GTIN strings to resolve to Coles products (barcode mode, Coles source). |

35 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "source": "fairprice",
  "maxItems": 25,
  "maxPagesPerQuery": 2,
  "mode": "search",
  "maxItemsPerQuery": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.2:

| Field | Label |
|---|---|
| `source` | Source |
| `name` | Name |
| `brand` | Brand |
| `price` | Price |
| `wasPrice` | Was Price |
| `originalPrice` | Original Price |
| `discountPercent` | Discount Percent |
| `unitPrice` | Unit Price |
| `savingsPercent` | Savings Percent |
| `isOnSpecial` | Is On Special |
| `onSale` | On Sale |
| `promotionType` | Promotion Type |
| `barcode` | Barcode |
| `categoryPathText` | Category Path Text |
| `category` | Category |
| `availability` | Availability |
| `inStock` | In Stock |
| `storeId` | Store Id |
| `productUrl` | Product Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `productUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/grocery-prices-and-specials-coles-fairprice-morrisons-and-more.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
