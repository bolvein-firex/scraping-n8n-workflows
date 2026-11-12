# Facebook Page Photo Gallery & Engagement Scraper: free n8n workflow

A free n8n workflow that runs the [Facebook Page Photo Gallery & Engagement Scraper](https://apify.com/vexaloom-labs/facebook-page-photo-gallery-and-engagement-scraper) Apify Actor and returns `photoUrl`, `imageUrl`, `thumbnailUrl`, `commentsCount`, `shareCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Facebook page photo gallery scraper
- Platform: Facebook
- Workflow file: [workflows/facebook-page-photo-gallery-and-engagement-scraper.json](../workflows/facebook-page-photo-gallery-and-engagement-scraper.json) (raw: `https://raw.githubusercontent.com/bolvein-firex/scraping-n8n-workflows/main/workflows/facebook-page-photo-gallery-and-engagement-scraper.json`)
- Actor: https://apify.com/vexaloom-labs/facebook-page-photo-gallery-and-engagement-scraper
- Agent skill for the same Actor: https://github.com/bolvein-firex/scraping-skills/blob/main/skills/facebook-page-photo-gallery-and-engagement-scraper/SKILL.md

## What it does

Collect photos from public Facebook pages, profiles, and albums with full-resolution image URLs, alt text, captions, reaction breakdowns, share and comment counts, and tagged people.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `startUrls` | array | yes |  | Facebook page, profile, photos tab, tagged tab, albums tab, album, or single-photo URL. Bare handles such as nasa are accepted too. |
| `resultsLimit` | integer | no | 100 | Global cap across all Start URLs. The actor keeps paginating until this many photos are collected or the source runs out. |
| `newerThan` | string | no |  | Only include photos posted on or after this date (YYYY-MM-DD). Applied by Facebook for page and tagged tabs. |
| `olderThan` | string | no |  | Only include photos posted on or before this date (YYYY-MM-DD). Applied by Facebook for page and tagged tabs. |
| `photoTab` | string | no | uploaded | For page and profile URLs: photos uploaded by the page, or photos where the page is tagged by others. Ignored for album and photo URLs. |
| `includeAlbums` | boolean | no | false | For page and profile URLs, also walk every album listed on the page's Albums tab and collect its photos. A photos_albums URL implies this automatically. |
| `includeDetails` | boolean | no | true | Open each photo to add its caption, timestamp, reactions, comments, shares, tagged people, owner, album, and post link. |
| `storeImages` | boolean | no | true | Copy each full-size image and thumbnail to Apify storage and return non-expiring URLs. The signed Facebook originals and their expiry are kept in the record. |

Starter input (edit it in **Configure input**):

```json
{
  "startUrls": [
    {
      "url": "https://www.facebook.com/humansofnewyork/photos"
    }
  ],
  "resultsLimit": 1
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `photoId` | Photo ID |
| `photoUrl` | Photo URL |
| `imageUrl` | Image |
| `thumbnailUrl` | Thumbnail |
| `caption` | Caption |
| `pageName` | Page |
| `timestamp` | Posted |
| `reactionsTotal` | Reactions |
| `commentsCount` | Comments |
| `shareCount` | Shares |

The full dataset has 34 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `postUrl` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://raw.githubusercontent.com/bolvein-firex/scraping-n8n-workflows/main/workflows/facebook-page-photo-gallery-and-engagement-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
