# Crunchbase News & Funding Coverage Scraper: free n8n workflow

A free n8n workflow that runs the [Crunchbase News & Funding Coverage Scraper](https://apify.com/vexaloom-labs/crunchbase-news-and-funding-coverage-scraper) Apify Actor and returns `title`, `publishedDate`, `authorName`, `categoryNames`, `readingTimeMinutes` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Crunchbase news scraper
- Platform: Crunchbase
- Workflow file: [workflows/crunchbase-news-and-funding-coverage-scraper.json](../workflows/crunchbase-news-and-funding-coverage-scraper.json) (import link: `https://scraperfinder.com/n8n/crunchbase-news-and-funding-coverage-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/crunchbase-news-and-funding-coverage-scraper/
- Actor: https://apify.com/vexaloom-labs/crunchbase-news-and-funding-coverage-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/crunchbase-news-and-funding-coverage-scraper/

## Watch the Short

- [Your startup funding coverage is already dated](https://www.youtube.com/shorts/lNlGkZZO5Rs)

## What it does

Extract Crunchbase News articles on startup funding, M&A, IPOs and tech trends. Search by keyword or filter by category, tag, author or date. Returns full text, authors, taxonomy, media, SEO metadata and funding hints.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | latest | Choose what to collect. Latest news, a keyword search, the Funding reports section, or a specific category, tag, author or article list. |
| `search` | string | no |  | Free-text keyword matched against article titles and body text. Required in Keyword search mode; optional as an extra filter in the other list modes. |
| `categories` | array | no |  | Category slugs, names or numeric IDs, combined with OR. Examples: venture, startups, ai, ma, ipo, data (Funding reports). |
| `tags` | array | no |  | Tag slugs, names or numeric IDs, combined with OR. Examples: unicorn, funding, seed-funding, venture-funding. |
| `authors` | array | no |  | Author slugs, names or numeric IDs, combined with OR. Examples: cap-joanna, Joanna Glasner. |
| `urls` | array | no |  | Used by the By article URLs or IDs mode. Paste full news.crunchbase.com article URLs, numeric article IDs (as text) or slugs. |
| `publishedAfter` | string | no |  | Only articles published on or after this date. Use YYYY-MM-DD or a full ISO 8601 timestamp. Leave empty for no lower bound. |
| `publishedBefore` | string | no |  | Only articles published on or before this date. Use YYYY-MM-DD or a full ISO 8601 timestamp. Leave empty for no upper bound. |
| `orderBy` | string | no | date | Order of returned articles. Relevance is only available when a search keyword is set. |
| `order` | string | no | desc | Ascending or descending. |
| `includeContent` | boolean | no | true | Include the full article body in the content field. Turn off for a smaller, faster dataset that still includes title, excerpt, authors, taxonomy, media and funding hints. |
| `maxItems` | integer | no | 50 | Maximum number of articles to return. The Crunchbase News archive currently holds about 8,800 articles. |

Starter input (edit it in **Configure input**):

```json
{
  "includeContent": false,
  "maxItems": 25,
  "search": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `title` | Title |
| `publishedDate` | Published |
| `authorName` | Author |
| `categoryNames` | Categories |
| `readingTimeMinutes` | Read (min) |
| `url` | URL |

The full dataset has 37 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/crunchbase-news-and-funding-coverage-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
