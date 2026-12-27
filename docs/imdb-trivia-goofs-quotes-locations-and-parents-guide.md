# IMDb Trivia, Goofs, Quotes, Locations & Parents Guide: free n8n workflow

A free n8n workflow that runs the [IMDb Trivia, Goofs, Quotes, Locations & Parents Guide](https://apify.com/crawlyth-forge/imdb-title-extras-trivia-goofs-quotes) Apify Actor and returns `title`, `year`, `section`, `text`, `interestUpVotes` and more as clean, deduped rows for Google Sheets or your next node.

- Job: IMDb trivia, goofs, quotes, locations
- Platform: IMDb
- Workflow file: [workflows/imdb-trivia-goofs-quotes-locations-and-parents-guide.json](../workflows/imdb-trivia-goofs-quotes-locations-and-parents-guide.json) (import link: `https://scraperfinder.com/n8n/imdb-trivia-goofs-quotes-locations-and-parents-guide.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/imdb-trivia-goofs-quotes-locations-and-parents-guide/
- Actor: https://apify.com/crawlyth-forge/imdb-title-extras-trivia-goofs-quotes
- Agent skill for the same Actor: https://scraperfinder.com/skills/imdb-trivia-goofs-quotes-locations-and-parents-guide/

## What it does

Extract IMDb's editorial layers for any movie, series or episode: trivia, goofs by category, quotes with characters, filming locations, parents guide items with severity votes, soundtrack, connections, crazy credits, alternate versions, taglines, keywords and FAQs. Search or pass IDs/URLs.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | byIds | Fetch titles by IMDb ID/URL, or find titles with an IMDb search query and expand each match. |
| `titleIds` | array | no |  | Title IDs such as tt0111161 or full IMDb title URLs. Used in byIds mode. |
| `searchQuery` | string | no |  | Free-text title search used in search mode. Combine with the advanced filters below. |
| `sections` | array | no |  | Editorial sections to export. Each item becomes one dataset row. Leave empty to export all twelve sections. |
| `goofCategories` | array | no |  | Only keep goofs in these categories. Leave empty for all categories. |
| `connectionCategories` | array | no |  | Only keep movie connections of these types. Leave empty for all types. |
| `parentsGuideCategories` | array | no |  | Only keep parents guide items in these categories. Leave empty for all five. |
| `excludeSpoilers` | boolean | no | false | Drop items flagged as spoilers by IMDb. |
| `minInterestScore` | integer | no |  | Drop items with fewer 'interested' votes than this. Items without a vote count are kept. |
| `maxItemsPerSection` | integer | no | 50 | Maximum number of items to fetch from each section of each title. |
| `maxItems` | integer | no | 1000 | Stop after this many dataset rows across all titles and sections. |
| `maxTitles` | integer | no | 5 | In search mode, expand at most this many matched titles. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "titleIds": [
    "tt0111161"
  ],
  "sections": [
    "trivia"
  ],
  "maxItemsPerSection": 1,
  "maxItems": 25,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `imdbId` | Imdb Id |
| `title` | Title |
| `year` | Year |
| `section` | Section |
| `text` | Text |
| `category` | Category |
| `isSpoiler` | Is Spoiler |
| `interestUpVotes` | Interest Up Votes |
| `imdbUrl` | Imdb Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/imdb-trivia-goofs-quotes-locations-and-parents-guide.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
