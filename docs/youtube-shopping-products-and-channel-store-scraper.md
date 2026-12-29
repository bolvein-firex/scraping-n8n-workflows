# YouTube Shopping Products & Channel Store Scraper: free n8n workflow

A free n8n workflow that runs the [YouTube Shopping Products & Channel Store Scraper](https://apify.com/xyrelith-data/youtube-shopping-scraper) Apify Actor and returns `productTitle`, `priceText`, `merchantName`, `shelfTitle`, `channelName` and more as clean, deduped rows for Google Sheets or your next node.

- Job: YouTube shopping products scraper
- Platform: YouTube
- Workflow file: [workflows/youtube-shopping-products-and-channel-store-scraper.json](../workflows/youtube-shopping-products-and-channel-store-scraper.json) (import link: `https://scraperfinder.com/n8n/youtube-shopping-products-and-channel-store-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/youtube-shopping-products-and-channel-store-scraper/
- Actor: https://apify.com/xyrelith-data/youtube-shopping-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/youtube-shopping-products-and-channel-store-scraper/

## What it does

Extract products creators sell or tag on YouTube: channel Store shelves, watch-page merchandise shelves and tagged-product panels, with prices, merchants, images and clean product links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | channelStore | What to scrape: a channel Store tab, products tagged in specific videos, a full channel scan (Store plus latest videos and Shorts), a YouTube search for shopping-badged videos, or… |
| `channels` | array | no |  | Channel handles, URLs or IDs for the channel modes. Accepts @handle, /channel/UC..., /c/name, /user/name or a bare UC... ID. Example: @LofiGirl. |
| `videos` | array | no |  | Video URLs or 11-character IDs for the specific-videos mode, including live streams and Shorts links. Example: `https://www.youtube.com/watch?v=jfKfPfyJRdk.` |
| `searchQueries` | array | no |  | Keywords for search mode. YouTube results are filtered to videos that show a Shopping product badge, then their product cards are collected. |
| `maxVideosPerChannel` | integer | no | 10 | Latest uploads to inspect for product tags in channel full scan mode. 0 scans the Store tab only. |
| `maxVideosPerSearch` | integer | no | 20 | Shopping-badged search results to open per query in search or mixed mode. |
| `includeShorts` | boolean | no | true | Also scan the channel's Shorts tab for product cards in channelScan and mixed modes. Direct Shorts URLs are always supported. |
| `includeDescriptionLinks` | boolean | no | false | Add low-confidence external links found in video descriptions as separate rows. They may be sponsors or websites, not confirmed products, and get no invented title or price. |
| `maxProductsPerInput` | integer | no | 200 | Product rows to collect for each channel or video before moving to the next input. |
| `maxItems` | integer | no | 1000 | Dataset rows to collect across the whole run, including per-input status rows. |
| `deduplicate` | boolean | no | true | Keep one row per product, merging a product that appears in several shelves or on several inputs. |
| `includeInputStatus` | boolean | no | true | Add one row per channel or video showing whether a store or product panel exists, plus counts. Useful for channels without a store. |

3 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "channels": [
    "@LofiGirl"
  ],
  "maxVideosPerChannel": 0,
  "maxVideosPerSearch": 5,
  "includeShorts": false,
  "maxProductsPerInput": 2,
  "maxItems": 25,
  "mode": "channelStore"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.7:

| Field | Label |
|---|---|
| `productTitle` | Product |
| `priceText` | Price |
| `merchantName` | Merchant |
| `shelfTitle` | Shelf |
| `videoId` | Video |
| `channelName` | Channel |
| `productUrl` | Product URL |

The full dataset has 39 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `productUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/youtube-shopping-products-and-channel-store-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
