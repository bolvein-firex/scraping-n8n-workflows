# Goodreads Book, Author & Listopia List Scraper: free n8n workflow

A free n8n workflow that runs the [Goodreads Book, Author & Listopia List Scraper](https://apify.com/dataspryva/goodreads-book-author-and-listopia-list-scraper) Apify Actor and returns `title`, `primaryAuthor`, `averageRating`, `ratingsCount`, `publishedYear` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Goodreads book, author scraper
- Platform: Goodreads
- Workflow file: [workflows/goodreads-book-author-and-listopia-list-scraper.json](../workflows/goodreads-book-author-and-listopia-list-scraper.json) (raw: `https://raw.githubusercontent.com/bolvein-firex/scraping-n8n-workflows/main/workflows/goodreads-book-author-and-listopia-list-scraper.json`)
- Actor: https://apify.com/dataspryva/goodreads-book-author-and-listopia-list-scraper
- Agent skill for the same Actor: https://github.com/bolvein-firex/scraping-skills/blob/main/skills/goodreads-book-author-and-listopia-list-scraper/SKILL.md

## Watch the Short

- [Goodreads books already fit your launch sheet](https://www.youtube.com/shorts/e5x8QW7iaI4)

## What it does

Look up Goodreads books by URL, search query, or ISBN, or pull every book by an author, in a series, on a Listopia list, shelf, or genre page. Filter by rating, ratings count, publish year, language, genre, or author.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | auto | What to scrape. Auto runs every non-empty input you provide. |
| `bookUrls` | array | no | [] | Goodreads book URLs, bare book IDs, or ISBNs. Used by books, reviews, editions, similar, and bookLists. (mode=books, reviews, editions, similar, bookLists, auto) |
| `searchQueries` | array | no | [] | Titles, authors, or keywords to search for. (mode=search, auto) |
| `isbns` | array | no | [] | ISBN-10 or ISBN-13 values. Hyphens and spaces are accepted. (mode=isbns, auto) |
| `authorUrls` | array | no | [] | Goodreads author URLs or bare author IDs. (mode=authors, auto) |
| `seriesUrls` | array | no | [] | Goodreads series URLs or bare series IDs. (mode=series, auto) |
| `listUrls` | array | no | [] | Listopia /list/show/ URLs or bare list IDs. (mode=lists, auto) |
| `shelfNames` | array | no | [] | Popular shelf names such as mystery, fantasy, or historical-fiction. (mode=shelves, auto) |
| `genreNames` | array | no | [] | Genre slugs such as fantasy, romance, or science-fiction. (mode=genres, auto) |
| `maxItems` | integer | no | 50 | Hard cap on every record emitted in the run, including review, edition, quote, list, and summary records. |
| `detailLevel` | string | no | full | Full returns complete book records. Listing returns lighter row records for search, author, series, list, shelf, and genre results. |
| `includeMetadata` | boolean | no | false | Also emit one author, series, or Listopia summary record alongside the books. |

23 more optional fields on the Actor's Input tab.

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

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `title` | Title |
| `primaryAuthor` | Author |
| `averageRating` | Rating |
| `ratingsCount` | # Ratings |
| `publishedYear` | Year |
| `url` | URL |

The full dataset has 7 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://raw.githubusercontent.com/bolvein-firex/scraping-n8n-workflows/main/workflows/goodreads-book-author-and-listopia-list-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
