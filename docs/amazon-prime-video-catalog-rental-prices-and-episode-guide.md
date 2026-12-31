# Amazon Prime Video Catalog, Rental Prices & Episode Guide: free n8n workflow

A free n8n workflow that runs the [Amazon Prime Video Catalog, Rental Prices & Episode Guide](https://apify.com/crawlyth-forge/amazon-prime-video-catalog) Apify Actor and returns `title`, `releaseYear`, `imdbRating`, `amazonRating`, `minRentPrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Amazon prime video catalog, rental prices
- Platform: Amazon
- Workflow file: [workflows/amazon-prime-video-catalog-rental-prices-and-episode-guide.json](../workflows/amazon-prime-video-catalog-rental-prices-and-episode-guide.json) (import link: `https://scraperfinder.com/n8n/amazon-prime-video-catalog-rental-prices-and-episode-guide.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/amazon-prime-video-catalog-rental-prices-and-episode-guide/
- Actor: https://apify.com/crawlyth-forge/amazon-prime-video-catalog
- Agent skill for the same Actor: https://scraperfinder.com/skills/amazon-prime-video-catalog-rental-prices-and-episode-guide/

## Watch the Short

- [Your Prime Video catalog checks in one sheet](https://www.youtube.com/shorts/J8Ni6HzER2k)

## What it does

Structured Prime Video catalog data: search titles, browse storefront collections and Top 10 charts, open Prime Video title URLs or IDs and resolve IMDb IDs. Returns ratings, cast, genres, availability, rent/buy prices per quality, bundles, seasons and episodes across nine markets.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | titles | What to scrape. Search keywords, browse collections, look up exact titles, or resolve IMDb IDs. |
| `searchQueries` | array | no | [] | One or more keywords or title names (mode=search). Each query returns up to about 60 Prime Video matches, then duplicates are removed. |
| `collectionUrls` | array | no | [] | Shortcuts or URLs (mode=collections). Shortcuts: home, movies, tv, top10, rent-or-buy, channel:paramountplus. URLs: any Prime Video storefront, browse, /channel/ or Top 10 page. |
| `titleIds` | array | no | [] | Prime Video title URLs, 10-character Amazon IDs (e.g. B07K6XX8TB) or global title IDs (amzn1.dv.gti...). Season IDs, series IDs and bundle IDs are accepted. |
| `imdbIds` | array | no | [] | IMDb title IDs such as tt2709692 (mode=imdbIds). Each ID is resolved to its title and year, then matched to Prime Video. |
| `market` | string | no | US | Prime Video storefront market. Prices, availability, Top 10 charts and language metadata follow this market. |
| `contentTypes` | array | no | [] | Keep only these record types (empty = any). 'series' is a whole TV show; 'season' is a single season row. Episode rows follow their series/season and are not filtered separately. |
| `availability` | array | no | [] | Keep titles with at least one of these offers (empty = any). Read from Prime's own storefront messages and buy box. |
| `genre` | string | no | any | Keep titles in this Prime Video genre. Matched against Prime's genre IDs and labels, so it works across localized storefronts. |
| `yearFrom` | integer | no |  | Drop titles released before this year. |
| `yearTo` | integer | no |  | Drop titles released after this year. |
| `minImdbRating` | number | no |  | Drop titles below this IMDb score. Titles without an IMDb score are dropped when this is set. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "titleIds": [
    "B07K6XX8TB"
  ],
  "includeEpisodes": false,
  "maxEpisodesPerTitle": 10,
  "expandCollections": false,
  "maxItems": 25,
  "mode": "titles"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.7:

| Field | Label |
|---|---|
| `titleType` | Type |
| `title` | Title |
| `releaseYear` | Year |
| `imdbRating` | IMDb |
| `amazonRating` | Amazon |
| `availability` | Availability |
| `minRentPrice` | Rent from |
| `minBuyPrice` | Buy from |
| `url` | URL |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/amazon-prime-video-catalog-rental-prices-and-episode-guide.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
