# Zlaté stránky Slovak Business & Review Finder: free n8n workflow

A free n8n workflow that runs the [Zlaté stránky Slovak Business & Review Finder](https://apify.com/dataspryva/zlat-str-nky-slovak-business-and-review-finder) Apify Actor and returns `name`, `categories`, `phone`, `rating`, `reviewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Zlaté stránky slovak business
- Platform: Zlaté
- Workflow file: [workflows/zlate-stranky-slovak-business-and-review-finder.json](../workflows/zlate-stranky-slovak-business-and-review-finder.json) (import link: `https://scraperfinder.com/n8n/zlate-stranky-slovak-business-and-review-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/zlate-stranky-slovak-business-and-review-finder/
- Actor: https://apify.com/dataspryva/zlat-str-nky-slovak-business-and-review-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/zlate-stranky-slovak-business-and-review-finder/

## Watch the Short

- [Find the reviews behind the star ratings](https://www.youtube.com/shorts/o7QvcSSIMWA)

## What it does

Search Slovakia's Zlaté stránky directory by keyword or trade category, or fetch exact business pages, and get address, contact details, opening hours, rating, and customer reviews for each one.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `searchQuery` | string | no | reštaurácia | Free-text keyword, e.g. business name, trade, or service ("reštaurácia", "kaderníctvo", "advokáti"). |
| `searchQueries` | array | no | [] | Run several keyword searches in one run (e.g. ["reštaurácia", "kaderníctvo"]). Results are de-duplicated and share the `maxItems` cap. Leave empty to use `searchQuery`. |
| `category` | string | no | reštaurácie | A Zlaté stránky category/trade search term. Type any term you find while browsing the site's category index at zlatestranky.sk/rubriky-az/, or copy one of the 51 curated examples… |
| `city` | string | no |  | Restrict results to a Slovak city or town, matching zlatestranky.sk's own city-scoped URLs. Works with any mode. Leave empty for nationwide results. |
| `cities` | array | no | [] | Restrict results to several Slovak cities/towns in one run (e.g. ["Bratislava", "Košice"]). Leave empty to use `city`. |
| `urls` | array | no | [] | Full zlatestranky.sk detail-page URLs, e.g. `https://www.zlatestranky.sk/firmy/Bratislava/H681768/Luigi+No.+1,+s.r.o./`. |
| `keyword` | string | no |  | Only keep results whose name, description, categories, or services contain this text (case- and diacritics-insensitive). |
| `minRating` | number | no |  | Drop businesses with a review rating below this value. |
| `openNowOnly` | boolean | no | false | Only emit businesses currently marked as open on zlatestranky.sk. |
| `fetchDetails` | boolean | no | false | For search/byCategory modes: visit each business's detail page to also collect review count, full per-day opening hours, services offered, accepted payment methods, related… |
| `maxItems` | integer | no | 30 | Hard cap on emitted records. |

1 more optional field on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "search",
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 30, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `name` | Name |
| `categories` | Categories |
| `city` | City |
| `fullAddress` | Full Address |
| `phone` | Phone |
| `rating` | Rating |
| `reviewCount` | Review Count |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/zlate-stranky-slovak-business-and-review-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
