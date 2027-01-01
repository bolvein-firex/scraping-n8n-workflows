# IMDb People & Celebrity Profile Scraper: free n8n workflow

A free n8n workflow that runs the [IMDb People & Celebrity Profile Scraper](https://apify.com/crawlyth-forge/imdb-people-scraper) Apify Actor and returns `name`, `title`, `year`, `category`, `event` and more as clean, deduped rows for Google Sheets or your next node.

- Job: IMDb people scraper
- Platform: IMDb
- Workflow file: [workflows/imdb-people-and-celebrity-profile-scraper.json](../workflows/imdb-people-and-celebrity-profile-scraper.json) (import link: `https://scraperfinder.com/n8n/imdb-people-and-celebrity-profile-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/imdb-people-and-celebrity-profile-scraper/
- Actor: https://apify.com/crawlyth-forge/imdb-people-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/imdb-people-and-celebrity-profile-scraper/

## What it does

Export IMDb people data cookielessly: celebrity profiles, full filmography, award history, STARmeter ranks, birthdays and cast/crew lists, with optional trivia, trademarks, quotes and salary rows.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | byIds | Choose people by IMDb name ID, search by name, expand a title's cast and crew, read the Most Popular Celebs chart, or list people born on a day. |
| `nameIds` | array | no | ["nm0000138"] | Name IDs such as nm0000138, or full IMDb name URLs. Deduplicated. Used in byIds mode. |
| `searchQuery` | string | no |  | Free-text name search, for example 'leonardo dicaprio' or 'meryl streep'. Used in search mode. |
| `titleIds` | array | no | ["tt0111161"] | Title IDs such as tt0111161, or full IMDb title URLs, whose full cast and crew are expanded into people. Used in titleCredits mode. |
| `monthDay` | string | no | 11-11 | Birthday to list in bornToday mode: MM-DD, --MM-DD or YYYY-MM-DD. Leave empty to use today's date (UTC). |
| `sections` | array | no | ["profile"] | Rows to export. Profile is one row per person; the other sections add one row per filmography credit, award, trivia item, trademark, quote or salary record. |
| `profession` | array | no |  | Keep only people whose IMDb professions match at least one selected value. Applied after profile fetch. |
| `birthYearFrom` | integer | no |  | Earliest birth year (inclusive). People with no known birth date are excluded when either bound is set. |
| `birthYearTo` | integer | no |  | Latest birth year (inclusive). People with no known birth date are excluded when either bound is set. |
| `lifeStatus` | string | no | any | Filter by whether IMDb lists a death date. |
| `minCredits` | integer | no | 0 | Keep people with at least this many total filmography credits. 0 disables the filter. |
| `hasAwards` | boolean | no | false | Keep only people with at least one award nomination or win. |

4 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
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
| `name` | Name |
| `title` | Title |
| `year` | Year |
| `category` | Category |
| `event` | Event |
| `isWinner` | Is Winner |
| `text` | Text |
| `imdbUrl` | Imdb Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/imdb-people-and-celebrity-profile-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
