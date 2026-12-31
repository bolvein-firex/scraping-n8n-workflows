# Multi-Site Used Car Search: AutoTempest, iSeeCars & More: free n8n workflow

A free n8n workflow that runs the [Multi-Site Used Car Search: AutoTempest, iSeeCars & More](https://apify.com/crawlyth-forge/autotempest-multi-site-used-car-search-scraper) Apify Actor and returns `source`, `title`, `year`, `price`, `priceCurrency` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Multi-Site used car search
- Platform: Multi-Site
- Workflow file: [workflows/multi-site-used-car-search-autotempest-iseecars-and-more.json](../workflows/multi-site-used-car-search-autotempest-iseecars-and-more.json) (import link: `https://scraperfinder.com/n8n/multi-site-used-car-search-autotempest-iseecars-and-more.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/multi-site-used-car-search-autotempest-iseecars-and-more/
- Actor: https://apify.com/crawlyth-forge/autotempest-multi-site-used-car-search-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/multi-site-used-car-search-autotempest-iseecars-and-more/

## What it does

Search used-car listings from AutoTempest, iSeeCars, CarSensor Japan, ClassicCars.com, Autotrader.ca, AutoScout24 and Bring a Trailer by make, model, year, price and mileage. Get VINs, deal ratings, dealer details, photos and direct listing links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | autotempest | Which used-car site to query. Every record includes a `source` field with this value. AutoTempest is the default aggregator; the other sources query their own marketplaces… |
| `mode` | string | no | search | `Search by filters` builds a search from the fields below. `Paste URLs` scrapes pasted search/results (or listing) URLs and auto-detects the site from each URL's host. |
| `searchUrls` | array | no | [] | One or more public search, results or listing URLs from any supported site. Each URL keeps its own site filters; the actor detects the site from the host. |
| `listingIds` | array | no | [] | Listing IDs or full listing URLs to fetch directly. Supported: CarSensor IDs (`AU...`), ClassicCars.com numeric IDs, iSeeCars search URLs, Autotrader.ca search URLs, AutoScout24… |
| `dealerUrl` | string | no |  | ClassicCars.com dealer or auction-house page URL or `id/slug` (e.g. `https://classiccars.com/listings/dealer/921168/spud-s-garage`), or an AutoScout24 dealer page URL. |
| `make` | string | no |  | Vehicle manufacturer. Choose a make or leave blank for any make. Each source receives its own native make format. |
| `makeCustom` | string | no |  | Free-text make override for makes not in the dropdown (e.g. a classic coachbuilder or a newly-added brand). Takes precedence over `make` if set. |
| `model` | string | no |  | Free-text model name, e.g. `camry`, `civic`, `f-150`, `911`. Used together with the make where the site supports model search. |
| `keywords` | string | no |  | Free-text keyword search against the listing title/description (e.g. `hybrid`, `one owner`, `low miles`). Leave blank to skip. |
| `zip` | string | no |  | US 5-digit ZIP code (ZIP+4 is truncated to 5 digits). Used by AutoTempest, iSeeCars and ClassicCars.com location searches; other sources ignore it. |
| `radius` | string | no | 50 | Distance from the ZIP code to include listings from (AutoTempest / ClassicCars.com / iSeeCars). `state`, `country` and `any` are AutoTempest-localization options. |
| `country` | string | no |  | Restrict ClassicCars.com listings to a country (or filter other sources by their published country when available). |

39 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "make": "toyota",
  "zip": "10001",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Title |
| `year` | Year |
| `make` | Make |
| `model` | Model |
| `price` | Price |
| `mileage` | Mileage |
| `priceCurrency` | Price Currency |
| `sourceSite` | Source Site |
| `listingUrl` | Listing Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `listingUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/multi-site-used-car-search-autotempest-iseecars-and-more.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
