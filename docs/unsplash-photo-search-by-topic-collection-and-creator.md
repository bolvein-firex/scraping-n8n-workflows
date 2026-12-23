# Unsplash Photo Search by Topic, Collection & Creator: free n8n workflow

A free n8n workflow that runs the [Unsplash Photo Search by Topic, Collection & Creator](https://apify.com/dataspryva/unsplash-photo-search-by-topic-collection) Apify Actor and returns `title`, `photographerName`, `orientation`, `width`, `likes` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Unsplash photo search
- Platform: Unsplash
- Workflow file: [workflows/unsplash-photo-search-by-topic-collection-and-creator.json](../workflows/unsplash-photo-search-by-topic-collection-and-creator.json) (import link: `https://scraperfinder.com/n8n/unsplash-photo-search-by-topic-collection-and-creator.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/unsplash-photo-search-by-topic-collection-and-creator/
- Actor: https://apify.com/dataspryva/unsplash-photo-search-by-topic-collection
- Agent skill for the same Actor: https://scraperfinder.com/skills/unsplash-photo-search-by-topic-collection-and-creator/

## Watch the Short

- [Build the photo shortlist before the client meeting](https://www.youtube.com/shorts/X227KkxNLKE)

## What it does

Search Unsplash photos by keyword, topic, collection, photographer, photo URL, or related photo. Returns five image sizes, photographer attribution, EXIF, location, tags, topics, likes, and engagement counts. No API key, login, or proxy setup.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to scrape. Each mode has its own list field below. |
| `searchQueries` | array | no | ["nature"] | One or more keywords, e.g. `nature`, `coffee shop`, `minimal workspace`. Each query is searched separately. |
| `topicSlugs` | array | no | [] | One or more curated Unsplash photo topics. |
| `collectionIds` | array | no | [] | Collection IDs or collection URLs, e.g. `1065396` or `https://unsplash.com/collections/1065396/...`. |
| `usernames` | array | no | [] | Photographer usernames with or without `@`, or profile URLs, e.g. `v2osk` or `https://unsplash.com/@v2osk`. |
| `photoIds` | array | no | [] | Unsplash photo IDs, slugs, or photo page URLs, e.g. `fWBZ9r4vO9M`. Used as lookup targets in byPhoto and as seed photos in byRelated. |
| `startUrls` | array | no | [] | Any mix of supported Unsplash search, topic, collection, photographer, or photo URLs. |
| `orientation` | string | no | any | Only keep photos of this orientation. The filter is exact and works in every mode. |
| `color` | string | no | any | Filter keyword searches by Unsplash's dominant-colour tag. Not supported on topic, collection, or portfolio feeds. |
| `freeOnly` | boolean | no | false | Exclude Unsplash+ (paid/locked) photos. Their full-size files require a separate Unsplash+ plan. |
| `searchOrderBy` | string | no | relevant | Sort keyword search results by best match or newest first. |
| `userOrderBy` | string | no | pinned | Sort a photographer's photos. Pinned matches the order shown on their Unsplash profile. |

3 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `title` | Title |
| `photographerName` | Photographer Name |
| `orientation` | Orientation |
| `width` | Width |
| `height` | Height |
| `likes` | Likes |
| `imageUrl` | Image Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/unsplash-photo-search-by-topic-collection-and-creator.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
