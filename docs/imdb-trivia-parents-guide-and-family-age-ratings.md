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
| `source` | string | no |  | Which site to scrape. IMDb exports editorial sections and content certificates; Common Sense Media reviews age and content breakdowns; Kids-In-Mind, BBFC, MPA, ESRB and PEGI… |
| `mode` | string | no | byIds | How to find records. byIds reads IMDb title IDs/URLs; search uses searchQuery for the selected source; byCategory browses Common Sense Media content types; byUrl fetches the URLs… |
| `searchQuery` | string | no |  | Free-text title search used in search mode for any source. For IMDb results, combine with the advanced title filters below. |
| `titleIds` | array | no | [] | IMDb title IDs such as tt0111161 or full IMDb title URLs. Used with source=imdb and mode=byIds. |
| `urls` | array | no | [] | One or more page URLs for the selected source (IMDb title pages, Common Sense Media reviews, Kids-In-Mind review pages, BBFC release pages, ESRB rating pages, PEGI game pages, or… |
| `sections` | array | no | [] | IMDb editorial sections to export. Each item becomes one dataset row. Leave empty to export all thirteen sections including content certificates. |
| `category` | string | no |  | Common Sense Media content type for byCategory browsing and to narrow search results. Leave All Types to search every type. |
| `minAgeRating` | integer | no |  | Common Sense Media only: keep reviews with an age recommendation greater than or equal to this value (0-18). |
| `maxAgeRating` | integer | no |  | Common Sense Media only: keep reviews with an age recommendation less than or equal to this value (0-18). |
| `goofCategories` | array | no | [] | IMDb only: keep goofs in these categories. Leave empty for all categories. |
| `connectionCategories` | array | no | [] | IMDb only: keep movie connections of these types. Leave empty for all types. |
| `parentsGuideCategories` | array | no | [] | IMDb only: keep parents guide items in these categories. Leave empty for all five. |

13 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "source": "imdb",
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
