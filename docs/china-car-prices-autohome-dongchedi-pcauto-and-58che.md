# China Car Prices: Autohome, Dongchedi, PCauto & 58che: free n8n workflow

A free n8n workflow that runs the [China Car Prices: Autohome, Dongchedi, PCauto & 58che](https://apify.com/crawlyth-forge/autohome-china-car-series-and-trim-price-finder) Apify Actor and returns `source`, `name`, `priceMinWan`, `priceMaxWan`, `rating` and more as clean, deduped rows for Google Sheets or your next node.

- Job: China car prices
- Platform: China
- Workflow file: [workflows/china-car-prices-autohome-dongchedi-pcauto-and-58che.json](../workflows/china-car-prices-autohome-dongchedi-pcauto-and-58che.json) (import link: `https://scraperfinder.com/n8n/china-car-prices-autohome-dongchedi-pcauto-and-58che.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/china-car-prices-autohome-dongchedi-pcauto-and-58che/
- Actor: https://apify.com/crawlyth-forge/autohome-china-car-series-and-trim-price-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/china-car-prices-autohome-dongchedi-pcauto-and-58che/

## What it does

Search China's new-car market across Autohome, Dongchedi, PCauto and 58che: brand catalogues, series and trims with guidance prices, specs, ratings and images, plus hot lists, new launches, sales rankings and brands.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | byBrand | What to fetch. `byBrand` and `bySeriesId` work on every source; `hotCars`/`newCars`/`byCarModel`/`brands`/`rank`/`news`/`videos` are Dongchedi homepage/API modes; `catalog`… |
| `source` | string | no | auto | Which car site to read. `auto` detects Autohome/Dongchedi/PCauto/58che from the mode and any pasted URLs (numeric series IDs default to Autohome unless you pick a source). |
| `brand` | string | no |  | First letter of the Autohome brand index (A-Z), e.g. `A` for Audi or `B` for BMW. Defaults to `A` when omitted. Ignored by the other sources. |
| `seriesIds` | array | no |  | Series IDs or page URLs to detail (mode=bySeriesId): Autohome IDs/URLs, Dongchedi IDs/URLs, PCauto `sg` IDs/URLs or 58che numeric IDs/URLs. Pasted URLs auto-detect the source. |
| `brandFilter` | string | no |  | Brand to browse in catalog mode. Dongchedi: brand ID or name (e.g. `858`, `吉利汽车`). PCauto: page segment or name (e.g. `nb2`, `b128`, `大众`). 58che: brand slug or name (e.g. |
| `carCategory` | string | no | all | Which homepage hot-car list to emit in mode=hotCars. |
| `carModel` | string | no |  | Car name to look up on the Dongchedi homepage lists, e.g. `凯美瑞`, `Model Y`, `奥迪A6L`. |
| `brandId` | string | no |  | Dongchedi hot-brand ID to emit in mode=byBrand. Defaults to `3` (Mercedes-Benz) when omitted. Also accepted as a catalog brand ID if `brandFilter` is empty. |
| `rankType` | string | no | retail | Which Dongchedi sales ranking to fetch: national retail volume, wholesale volume or local city registrations (local needs `cityName`). |
| `cityName` | string | no |  | Chinese city name for local registration rankings, e.g. `杭州`, `北京`, `上海`. Also passed to national ranking queries when set. |
| `fuelType` | string | no | any | Only return Dongchedi catalog series with this energy type. |
| `bodyType` | string | no | any | Only return Dongchedi catalog series in this body/class category. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "brand": "A",
  "maxItems": 25,
  "mode": "byBrand"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.2.1:

| Field | Label |
|---|---|
| `source` | Source |
| `name` | Name |
| `brandName` | Brand Name |
| `priceMinWan` | Price Min Wan |
| `priceMaxWan` | Price Max Wan |
| `carClass` | Car Class |
| `rating` | Rating |
| `trimCount` | Trim Count |
| `url` | Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/china-car-prices-autohome-dongchedi-pcauto-and-58che.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
