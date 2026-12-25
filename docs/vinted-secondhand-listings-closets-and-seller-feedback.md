# Vinted, Poshmark, Depop & Mercari Resale Listings: free n8n workflow

A free n8n workflow that runs the [Vinted, Poshmark, Depop & Mercari Resale Listings](https://apify.com/vexaloom-labs/vinted-secondhand-listings-closets-and-seller) Apify Actor and returns `source`, `title`, `price`, `priceAmount`, `priceCurrency` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Vinted, poshmark, depop
- Platform: Vinted
- Workflow file: [workflows/vinted-secondhand-listings-closets-and-seller-feedback.json](../workflows/vinted-secondhand-listings-closets-and-seller-feedback.json) (import link: `https://scraperfinder.com/n8n/vinted-secondhand-listings-closets-and-seller-feedback.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/vinted-secondhand-listings-closets-and-seller-feedback/
- Actor: https://apify.com/vexaloom-labs/vinted-secondhand-listings-closets-and-seller
- Agent skill for the same Actor: https://scraperfinder.com/skills/vinted-secondhand-listings-closets-and-seller-feedback/

## Watch the Short

- [Compare secondhand jacket prices in one sheet](https://www.youtube.com/shorts/VCHAQHB6-D8)

## What it does

Search secondhand listings on Vinted, Poshmark, Depop, Mercari, SidelineSwap, GoodBuy Gear, Rebag and Vestiaire by keyword, brand, size, condition and price, with details, photos, seller closets and feedback.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to scrape. Supported modes vary by source: search and byUrl on all listing sources; byUser (seller closet), byBrand, byCategory, byItem, byCatalog, byBrandSearch… |
| `source` | string | no |  | Marketplace to scrape. Each source keeps its own modes, filters and record fields; every record carries a `source` field. Defaults to Vinted when omitted. |
| `country` | string | no | com | Vinted market to query (27 Vinted country domains). Controls currency, language and local inventory; only used when source=vinted. |
| `searchText` | string | no |  | Free-text keyword or phrase searched on the selected source. Leave empty with a brand/category filter to browse. A bare Vinted run defaults to adidas. |
| `order` | string | no | relevance | Result ordering. Mapped to each marketplace’s native sort values; unsupported orders fall back to relevance. |
| `urls` | array | no | [] | Item, seller, brand, category or filtered-search URLs. Mixed Vinted country domains are supported; other sources accept their own listing URLs. |
| `userId` | string | no |  | Numeric user ID, username or member/profile URL. For Mercari/Poshmark/Depop seller modes a single user ID can also be used here. |
| `usernames` | array | no | [] | Poshmark or Depop seller usernames; accepts multiple sellers. |
| `sellerIds` | array | no | [] | Mercari numeric seller IDs; accepts multiple sellers. |
| `brandId` | string | no |  | Numeric Vinted brand ID or brand URL. Discover IDs with Search brand registry. |
| `catalogId` | string | no |  | Numeric Vinted category ID or /catalog/-slug URL. |
| `brandKeyword` | string | no |  | Keyword to search the Vinted brand registry. |

32 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "source": "vinted",
  "searchText": "adidas",
  "includeSellerProfile": false,
  "includeSellerListings": false,
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Title |
| `name` | Name |
| `brand` | Brand |
| `brandTitle` | Brand Title |
| `price` | Price |
| `priceAmount` | Price Amount |
| `priceCurrency` | Price Currency |
| `sellerLogin` | Seller Login |
| `sellerUsername` | Seller Username |
| `itemUrl` | Item Url |
| `productUrl` | Product Url |
| `url` | Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `productUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/vinted-secondhand-listings-closets-and-seller-feedback.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
