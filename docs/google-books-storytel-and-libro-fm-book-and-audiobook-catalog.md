# Google Books, Storytel & Libro.fm Book & Audiobook Catalog: free n8n workflow

A free n8n workflow that runs the [Google Books, Storytel & Libro.fm Book & Audiobook Catalog](https://apify.com/xyrelith-data/google-books-scraper) Apify Actor and returns `source`, `title`, `authors`, `averageRating`, `playStorePrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google books, storytel
- Platform: Google
- Workflow file: [workflows/google-books-storytel-and-libro-fm-book-and-audiobook-catalog.json](../workflows/google-books-storytel-and-libro-fm-book-and-audiobook-catalog.json) (import link: `https://scraperfinder.com/n8n/google-books-storytel-and-libro-fm-book-and-audiobook-catalog.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-books-storytel-and-libro-fm-book-and-audiobook-catalog/
- Actor: https://apify.com/xyrelith-data/google-books-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-books-storytel-and-libro-fm-book-and-audiobook-catalog/

## What it does

Search books, ebooks, audiobooks and magazines across Google Books, Storytel, Libro.fm, Issuu, PressReader, Open Library, Gutenberg, Internet Archive, Standard Ebooks, LibriVox, Apple Books and OverDrive—prices, ratings, narrators, categories.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch: keyword search, category/trending browse, exact lookup by URL/ID/ISBN, author or subject scan, Play Books prices, or Ngram trends. |
| `source` | string | no | google | Which book catalog to query. Pick `auto` to detect the source from a pasted URL. |
| `searchQuery` | string | no | the lord of the rings | Keywords for `search` mode, or the query for `playStoreSearch`. Google Books operators such as `intitle:`, `inauthor:`, `subject:` and `isbn:` also work. |
| `urls` | array | no | [] | URLs or IDs for lookup modes: Google Books/Play URLs or volume IDs, Storytel/Libro.fm book URLs, Issuu document URLs or paths, PressReader publication URLs/cids, Open Library… |
| `isbns` | array | no | [] | ISBN-10 or ISBN-13 values, with or without hyphens. Exact ISBN lookup is available on Google Books and Open Library; other sources fall back to a keyword lookup. |
| `authorNames` | array | no | [] | Author names for `byAuthor` mode, e.g. `Frank Herbert`. |
| `subjects` | array | no | [] | Subject or category names for `bySubject` and category browse modes, e.g. `Science Fiction`. |
| `ngramPhrases` | array | no | [] | Words or phrases to compare in `ngrams` mode, e.g. `dune`, `foundation`. |
| `username` | string | no |  | Issuu publisher username or profile URL for `browseByUser` mode. |
| `searchBy` | string | no | all | Which Libro.fm field to search: all fields, titles, authors, narrators, series, keyword or genres. |
| `searchFor` | string | no | books | Search Storytel books, series, authors or narrators. |
| `genre` | string | no | any | Genre for `browseByCategory` mode on Libro.fm. |

30 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "includeFullDetails": false,
  "includePlayStoreDetails": false,
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Title |
| `authors` | Authors |
| `publishedDate` | Published Date |
| `language` | Language |
| `averageRating` | Average Rating |
| `playStorePrice` | Play Store Price |
| `googleBooksUrl` | Google Books Url |

The full dataset has 24 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-books-storytel-and-libro-fm-book-and-audiobook-catalog.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
