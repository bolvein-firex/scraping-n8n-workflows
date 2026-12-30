# IMDb Trivia, Parents Guide & Family Age Ratings: free n8n workflow

A free n8n workflow that runs the [IMDb Trivia, Parents Guide & Family Age Ratings](https://apify.com/crawlyth-forge/imdb-title-extras-trivia-goofs-quotes) Apify Actor and returns `source`, `title`, `rating`, `ratingAuthority`, `ageRating` and more as clean, deduped rows for Google Sheets or your next node.

- Job: IMDb trivia, parents guide
- Platform: IMDb
- Workflow file: [workflows/imdb-trivia-parents-guide-and-family-age-ratings.json](../workflows/imdb-trivia-parents-guide-and-family-age-ratings.json) (import link: `https://scraperfinder.com/n8n/imdb-trivia-parents-guide-and-family-age-ratings.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/imdb-trivia-parents-guide-and-family-age-ratings/
- Actor: https://apify.com/crawlyth-forge/imdb-title-extras-trivia-goofs-quotes
- Agent skill for the same Actor: https://scraperfinder.com/skills/imdb-trivia-parents-guide-and-family-age-ratings/

## What it does

Extract IMDb trivia, goofs, quotes, filming locations, parents guide and content certificates, plus Common Sense Media, Kids-In-Mind, BBFC, MPA, ESRB and PEGI age ratings, content advice and review details for movies, TV and games.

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

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `imdbId` | Imdb Id |
| `title` | Title |
| `year` | Year |
| `releaseYear` | Release Year |
| `section` | Section |
| `rating` | Rating |
| `ratingAuthority` | Rating Authority |
| `ageRating` | Age Rating |
| `contentType` | Content Type |
| `text` | Text |

The full dataset has 3 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/imdb-trivia-parents-guide-and-family-age-ratings.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
