# Goodreads, Hardcover & Open Library Book and Author Data: free n8n workflow

A free n8n workflow that runs the [Goodreads, Hardcover & Open Library Book and Author Data](https://apify.com/dataspryva/goodreads-book-author-and-listopia-list-scraper) Apify Actor and returns `title`, `primaryAuthor`, `averageRating`, `ratingsCount`, `publishedYear` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Goodreads, hardcover
- Platform: Goodreads
- Workflow file: [workflows/goodreads-book-author-and-listopia-list-scraper.json](../workflows/goodreads-book-author-and-listopia-list-scraper.json) (import link: `https://scraperfinder.com/n8n/goodreads-book-author-and-listopia-list-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/goodreads-book-author-and-listopia-list-scraper/
- Actor: https://apify.com/dataspryva/goodreads-book-author-and-listopia-list-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/goodreads-book-author-and-listopia-list-scraper/

## Watch the Short

- [Goodreads books already fit your launch sheet](https://www.youtube.com/shorts/e5x8QW7iaI4)

## What it does

Scrape books, authors, series, reviews and lists from Goodreads, Hardcover and Open Library, plus GradeSaver study guides. Get ratings, genres, moods, editions, quotes, reading order, synopses and covers.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | auto | What to scrape. `auto` runs every non-empty input for the selected source. Source-specific modes are labelled in the option titles. |
| `source` | string | no | auto | Which site to scrape. `auto` detects Hardcover, GradeSaver or Open Library links in your URLs and otherwise uses Goodreads. All sources are public and cookieless. |
| `bookUrls` | array | no | [] | Book, guide, work, or ISBN inputs. Goodreads: book URLs/IDs/ISBNs; Hardcover: book URLs/slugs; GradeSaver: guide URLs/slugs; Open Library: work/edition URLs, IDs, or ISBNs. |
| `searchQueries` | array | no | [] | Titles, authors, or keywords to search for on the selected source. (mode=search, searchGuides, auto) |
| `isbns` | array | no | [] | ISBN-10 or ISBN-13 values. Hyphens and spaces are accepted. Works for Goodreads and Open Library. (mode=isbns, auto) |
| `authorUrls` | array | no | [] | Author URLs or IDs. Goodreads author URLs/IDs; Hardcover author URLs/slugs; Open Library author URLs/IDs. (mode=authors, byAuthor) |
| `authorName` | string | no |  | Author name, URL, or slug for Hardcover modes `byAuthor` and `authorProfile` (e.g. `Rebecca Yarros` or `https://hardcover.app/authors/rebecca-yarros`). |
| `seriesUrls` | array | no | [] | Goodreads series URLs or bare series IDs. (mode=series, auto). For Hardcover use `seriesName`. |
| `seriesName` | string | no |  | Exact series name for Hardcover `bySeries` (e.g. `The Empyrean`). Combine with `sortBy: seriesOrder` for reading order. |
| `listUrls` | array | no | [] | Listopia /list/show/ URLs or bare list IDs. (mode=lists, auto) |
| `shelfNames` | array | no | [] | Popular shelf names such as mystery, fantasy, or historical-fiction. (mode=shelves, auto) |
| `genreNames` | array | no | [] | Goodreads genre slugs such as fantasy, romance, or science-fiction. (mode=genres, auto). For other sources use `genre`. |

36 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "isbns",
  "bookUrls": [
    "https://www.goodreads.com/book/show/4671.The_Great_Gatsby"
  ],
  "isbns": [
    "9780743273565"
  ],
  "maxItems": 25,
  "maxReviewsPerBook": 3,
  "maxEditionsPerBook": 3,
  "quoteTags": [
    "love"
  ],
  "maxQuotesPerSource": 3,
  "maxSimilarPerBook": 5,
  "maxListsPerBook": 5
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.2:

| Field | Label |
|---|---|
| `title` | Title |
| `primaryAuthor` | Author |
| `averageRating` | Rating |
| `ratingsCount` | # Ratings |
| `publishedYear` | Year |
| `url` | URL |
| `source` | Source |

The full dataset has 7 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/goodreads-book-author-and-listopia-list-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
