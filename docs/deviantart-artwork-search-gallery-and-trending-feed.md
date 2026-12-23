# DeviantArt Artwork Search, Gallery & Trending Feed: free n8n workflow

A free n8n workflow that runs the [DeviantArt Artwork Search, Gallery & Trending Feed](https://apify.com/dataspryva/deviantart-artwork-search-gallery-and-trending) Apify Actor and returns `title`, `artistUsername`, `publishedAt`, `views`, `favourites` and more as clean, deduped rows for Google Sheets or your next node.

- Job: DeviantArt artwork search, gallery
- Platform: DeviantArt
- Workflow file: [workflows/deviantart-artwork-search-gallery-and-trending-feed.json](../workflows/deviantart-artwork-search-gallery-and-trending-feed.json) (import link: `https://scraperfinder.com/n8n/deviantart-artwork-search-gallery-and-trending-feed.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/deviantart-artwork-search-gallery-and-trending-feed/
- Actor: https://apify.com/dataspryva/deviantart-artwork-search-gallery-and-trending
- Agent skill for the same Actor: https://scraperfinder.com/skills/deviantart-artwork-search-gallery-and-trending-feed/

## Watch the Short

- [See which fantasy art is moving](https://www.youtube.com/shorts/PWCUtkVE180)

## What it does

Collect DeviantArt artwork by keyword, tag, artist gallery, Daily Deviations or direct URL. Returns signed images, stats, AI and maturity flags, licence, dimensions, tags and artist profile data.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Choose what to collect. |
| `searchQuery` | string | no | fantasy art | Keyword or phrase to search for. Supports DeviantArt search syntax. |
| `tag` | string | no |  | Tag slug or tag URL, for example fantasy or `https://www.deviantart.com/tag/fantasy.` |
| `username` | string | no |  | DeviantArt username or profile URL whose gallery should be collected. |
| `artworkUrls` | array | no |  | Artwork page URLs, /art/... links, or numeric deviation IDs. |
| `contentType` | string | no | all | Limit keyword searches to images or literature. |
| `order` | string | no | recommended | Order used when browsing a tag. |
| `includeDetails` | boolean | no | false | Open each artwork page to add tags, description, original dimensions, file size and watermark flag when available. |
| `includeArtistStats` | boolean | no | false | Open each artist profile to add watchers, deviation count, pageviews and join date. |
| `excludeMature` | boolean | no | false | Skip artwork flagged as mature or sensitive. |
| `maxItems` | integer | no | 30 | Maximum number of artwork records to return. |

Starter input (edit it in **Configure input**):

```json
{
  "mode": "tag",
  "tag": "fantasy",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `deviationId` | Deviation Id |
| `title` | Title |
| `artistUsername` | Artist Username |
| `publishedAt` | Published At |
| `views` | Views |
| `favourites` | Favourites |
| `deviationUrl` | Deviation Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/deviantart-artwork-search-gallery-and-trending-feed.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
