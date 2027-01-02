# IMDb, Rotten Tomatoes & Metacritic Movie Ratings Scraper: free n8n workflow

A free n8n workflow that runs the [IMDb, Rotten Tomatoes & Metacritic Movie Ratings Scraper](https://apify.com/nimbryxo-studio/imdb-top-charts-and-advanced-title-search) Apify Actor and returns `source`, `title`, `rating`, `ratingScale`, `metascore` and more as clean, deduped rows for Google Sheets or your next node.

- Job: IMDb, rotten tomatoes scraper
- Platform: IMDb
- Workflow file: [workflows/imdb-top-charts-and-advanced-title-search.json](../workflows/imdb-top-charts-and-advanced-title-search.json) (import link: `https://scraperfinder.com/n8n/imdb-top-charts-and-advanced-title-search.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/imdb-top-charts-and-advanced-title-search/
- Actor: https://apify.com/nimbryxo-studio/imdb-top-charts-and-advanced-title-search
- Agent skill for the same Actor: https://scraperfinder.com/skills/imdb-top-charts-and-advanced-title-search/

## Watch the Short

- [Test IMDb reviews before merch picks](https://www.youtube.com/shorts/DyN3DKQzLEk)

## What it does

Search IMDb titles, charts, reviews and episodes, and add Rotten Tomatoes Tomatometer and audience scores, Metacritic Metascores and TMDB discover and trending lists, with cast, genres, awards, box office and release data for movies and TV.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | topRated | What to fetch from IMDb: title search, direct IDs, a chart, the popularity meter, a filtered search, user reviews, or TV episodes. |
| `searchQuery` | string | no |  | Free-text title search, e.g. 'inception' or 'breaking bad'. Used in search mode. |
| `imdbIds` | array | no | [] | IMDb title IDs (e.g. tt0111161) or title URLs. Used by byId, reviews and episodes modes. In episodes mode, pass TV series IDs. |
| `reviewSortBy` | string | no | HELPFULNESS_SCORE | How to order reviews in reviews mode. |
| `reviewSortOrder` | string | no | DESC | Ascending or descending order for the review sort. |
| `excludeSpoilers` | boolean | no | false | Skip reviews flagged as containing spoilers. |
| `titleType` | string | no |  | Restrict results to one content type. Used in search, popular and advanced modes. |
| `genres` | array | no | [] | Filter by genres, e.g. Drama, Thriller, Sci-Fi. Multiple genres are combined with AND. Used in search and advanced modes. |
| `languages` | array | no | [] | Filter by spoken-language codes, e.g. en, fr, hi, ta. Multiple languages are combined with OR. Used in search and advanced modes. |
| `countries` | array | no | [] | Filter by country-of-origin codes, e.g. US, GB, IN, JP. Multiple countries are combined with OR. Used in search and advanced modes. |
| `runtimeMin` | integer | no |  | Only include titles at least this many minutes long. Used in search and advanced modes. |
| `runtimeMax` | integer | no |  | Only include titles at most this many minutes long. Used in search and advanced modes. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "inception",
  "maxItems": 25,
  "mode": "topRated"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `mediaType` | Media Type |
| `title` | Title |
| `name` | Name |
| `year` | Year |
| `rating` | Rating |
| `ratingScale` | Rating Scale |
| `metascore` | Metascore |
| `tomatometer` | Tomatometer |
| `audienceScore` | Audience Score |
| `userScore` | User Score |
| `imdbId` | Imdb Id |
| `tmdbId` | Tmdb Id |
| `tvmazeId` | Tvmaze Id |
| `seriesTitle` | Series Title |
| `seasonNumber` | Season Number |
| `episodeNumber` | Episode Number |

The full dataset has 3 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/imdb-top-charts-and-advanced-title-search.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
