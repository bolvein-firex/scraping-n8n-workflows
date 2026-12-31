# Pexels, Vecteezy & Mixkit Stock Photos, Videos & Icons: free n8n workflow

A free n8n workflow that runs the [Pexels, Vecteezy & Mixkit Stock Photos, Videos & Icons](https://apify.com/nimbryxo-studio/pexels-stock-media-scraper-2) Apify Actor and returns `source`, `prefix`, `packSlug`, `title`, `name` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Pexels, vecteezy
- Platform: Pexels,
- Workflow file: [workflows/pexels-stock-media-scraper.json](../workflows/pexels-stock-media-scraper.json) (import link: `https://scraperfinder.com/n8n/pexels-stock-media-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/pexels-stock-media-scraper/
- Actor: https://apify.com/nimbryxo-studio/pexels-stock-media-scraper-2
- Agent skill for the same Actor: https://scraperfinder.com/skills/pexels-stock-media-scraper/

## Watch the Short

- [Build the SEO image sheet without page hopping](https://www.youtube.com/shorts/8eZdJt-fTS0)

## What it does

Search free stock photos, videos, vectors, music and icons from Pexels, Vecteezy, Mixkit, StockSnap, Burst, Iconify and IconArchive, plus Imgflip meme templates: direct media links, sizes, photographers, licenses, tags and SVG icon data.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch from Pexels. Use Search by keyword for discovery, Look up media by ID/URL for exact assets, Photographer portfolio or Collection for a catalog, Similar media for… |
| `searchQueries` | array | no | [] | One or more keywords for mode=search, one per line. Each query is searched separately and duplicates are removed. Example: `nature`, `city skyline`, `coffee`. |
| `mediaType` | string | no | photos | Photos, videos, or both. `all` searches photos and videos and merges the results. Exact ID/URL lookups return the requested media type regardless of this setting. |
| `startUrls` | array | no | [] | Pexels search, photo, video, photographer, collection, image-file, or video-file URLs for mode=byUrl. Search URLs keep their orientation, size, color, people, and page filters. |
| `orientation` | string | no | all | Filter by media orientation. Applies to search, profile, and collection modes. |
| `size` | string | no | all | Pexels minimum-size filter. Photos: large is 24 MP, medium is 12 MP, small is 4 MP. Videos: large is 4K, medium is Full HD, small is HD. |
| `color` | string | no | all | Filter photos by dominant color. Use Color hex instead for an exact hex value. Photos only. |
| `colorHex` | string | no |  | Optional hex color such as `#2563eb` or `#fff`. Overrides the Color dropdown when set. Photos only. |
| `peopleCount` | string | no | all | Filter by how many people appear in the media. Applies to photos and videos. |
| `peopleAge` | string | no | all | Filter by the age of people in the media. Applies to photos and videos. |
| `locale` | string | no | en-US | Pexels locale for titles, descriptions, and search results. Search terms are used as typed. |
| `minWidth` | integer | no | 0 | Only return media at least this wide. 0 disables the filter. Enforced on each returned record. |

13 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "nature"
  ],
  "mediaIds": [
    "18872916"
  ],
  "username": "alex-ivanov-773258579",
  "collectionSlug": "aquatic-aesthetic-bw7dkse",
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
| `photoId` | Photo Id |
| `videoId` | Video Id |
| `imageId` | Image Id |
| `assetId` | Asset Id |
| `prefix` | Prefix |
| `packSlug` | Pack Slug |
| `memeId` | Meme Id |
| `title` | Title |
| `name` | Name |
| `photographerName` | Photographer Name |
| `authorName` | Author Name |
| `width` | Width |
| `height` | Height |
| `orientation` | Orientation |
| `durationSeconds` | Duration Seconds |
| `license` | License |
| `licenseUrl` | License Url |
| `attribution` | Attribution |
| `downloadUrl` | Download Url |
| `svgUrl` | Svg Url |
| `imageUrl` | Image Url |
| `pageUrl` | Page Url |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `videoId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/pexels-stock-media-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
