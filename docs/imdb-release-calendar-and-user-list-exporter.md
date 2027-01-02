# IMDb Release Calendar & User List Exporter: free n8n workflow

A free n8n workflow that runs the [IMDb Release Calendar & User List Exporter](https://apify.com/crawlyth-forge/imdb-release-calendar-user-lists) Apify Actor and returns `title`, `name`, `releaseDate`, `rating`, `userRating` and more as clean, deduped rows for Google Sheets or your next node.

- Job: IMDb release calendar
- Platform: IMDb
- Workflow file: [workflows/imdb-release-calendar-and-user-list-exporter.json](../workflows/imdb-release-calendar-and-user-list-exporter.json) (import link: `https://scraperfinder.com/n8n/imdb-release-calendar-and-user-list-exporter.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/imdb-release-calendar-and-user-list-exporter/
- Actor: https://apify.com/crawlyth-forge/imdb-release-calendar-user-lists
- Agent skill for the same Actor: https://scraperfinder.com/skills/imdb-release-calendar-and-user-list-exporter/

## What it does

Export upcoming movie, TV and episode releases by country, public IMDb custom lists and watchlists, and public user ratings. Filter the calendar by genre, popularity and date, monitor new or re-dated releases across runs, and get title or person details for every entry.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | releaseCalendar | Choose the IMDb surface: upcoming releases, a change monitor for the calendar, public custom lists, public watchlists, or public user ratings. |
| `maxItems` | integer | no | 500 | Stop after this many dataset rows. The daily test uses 1; raise it for complete lists or calendars. |
| `region` | string | no | US | Country whose release dates and calendar order IMDb should use (calendar modes only). |
| `releaseDateFrom` | string | no |  | Earliest release date in the selected region (YYYY-MM-DD). Leave empty to start from today. |
| `releaseDateTo` | string | no |  | Optional latest release date (YYYY-MM-DD). Leave empty for no end date. An inverted range returns no rows. |
| `comingSoonType` | string | no | MOVIE | Movie releases, TV series and mini-series, or individual TV episodes. |
| `genres` | array | no |  | Keep titles that have all selected genres (calendar modes only). Leave empty for every genre. |
| `maxPopularityRank` | integer | no |  | Keep titles at or better than this IMDb popularity rank (lower is more popular; calendar modes only). Titles without a rank are skipped when set. |
| `minVotes` | integer | no |  | Keep titles with at least this many IMDb votes (calendar modes only). Titles without votes are skipped when set. |
| `sortBy` | string | no | RELEASE_DATE | Order the release calendar by region release date or IMDb popularity. |
| `sortOrder` | string | no | ASC | Ascending or descending order for the calendar sort. |
| `emitNewOnFirstRun` | boolean | no | true | Calendar monitor: on the first run for this filter set, emit every current release as new. Turn off to only save a baseline. |

6 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.4:

| Field | Label |
|---|---|
| `imdbId` | Imdb Id |
| `title` | Title |
| `name` | Name |
| `releaseDate` | Release Date |
| `releaseDateCountry` | Release Date Country |
| `daysUntilRelease` | Days Until Release |
| `titleType` | Title Type |
| `rating` | Rating |
| `voteCount` | Vote Count |
| `popularityRank` | Popularity Rank |
| `listName` | List Name |
| `userRating` | User Rating |
| `changeType` | Change Type |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/imdb-release-calendar-and-user-list-exporter.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
