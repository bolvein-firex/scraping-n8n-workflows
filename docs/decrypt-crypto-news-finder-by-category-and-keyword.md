# Crypto News Finder: Decrypt, CryptoSlate & 10 Outlets: free n8n workflow

A free n8n workflow that runs the [Crypto News Finder: Decrypt, CryptoSlate & 10 Outlets](https://apify.com/dataspryva/decrypt-crypto-news-finder-by-category-and-keyword) Apify Actor and returns `title`, `authors`, `category`, `publishedAt`, `readingTimeMinutes` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Crypto news
- Platform: Crypto
- Workflow file: [workflows/decrypt-crypto-news-finder-by-category-and-keyword.json](../workflows/decrypt-crypto-news-finder-by-category-and-keyword.json) (import link: `https://scraperfinder.com/n8n/decrypt-crypto-news-finder-by-category-and-keyword.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/decrypt-crypto-news-finder-by-category-and-keyword/
- Actor: https://apify.com/dataspryva/decrypt-crypto-news-finder-by-category-and-keyword
- Agent skill for the same Actor: https://scraperfinder.com/skills/decrypt-crypto-news-finder-by-category-and-keyword/

## Watch the Short

- [Turn ticker news into a market brief](https://www.youtube.com/shorts/9wMkmbVIg3U)

## What it does

Search crypto and Web3 news from Decrypt, CryptoSlate, Cointelegraph, Bitcoin Magazine and more by keyword, category, tag, coin or author. Get full text, authors, images, dates, coins and CryptoSlate's live coin table.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch for the selected source. Decrypt supports all article modes; CryptoSlate adds coins and article URL lookup; RSS outlets support latest, search… |
| `source` | string | no |  | Outlet to read. Leave the default Auto to use Decrypt, or detect CryptoSlate automatically for legacy CryptoSlate modes/inputs; choose a source explicitly to force it. |
| `searchQuery` | string | no |  | Keyword or phrase matched against titles, excerpts and bodies (mode=search). E.g. bitcoin, ethereum, NFT. On non-Decrypt sources an empty query returns the latest articles. |
| `category` | string | no |  | One category or topic slug (mode=browseByCategory and as a filter in other modes). Decrypt uses its 47 validated categories; extra topic slugs (bitcoin, ethereum, altcoins… |
| `categories` | array | no | [] | Filter by several category or topic slugs at once. Applies to the selected source; unknown slugs for a source simply match nothing. |
| `tagSlugs` | array | no | [] | Filter by tag slugs, e.g. bitcoin, ethereum, regulation. Decrypt tags are native; WordPress outlets resolve tags natively and RSS feeds filter their current items. |
| `coinSlugs` | array | no | [] | Filter by coin slugs, names or ticker symbols, e.g. bitcoin, ethereum, SOL. Decrypt uses its native coin relation (and can return rows whose article omits coins); other sources… |
| `authorSlugs` | array | no | [] | Filter by author slugs, e.g. jose, waynej. Decrypt uses native author slugs (returned in each record); other outlets map bylines to slugs. |
| `articleIds` | array | no | [] | Article IDs or URLs (mode=byId or articleDetails). Accepts Decrypt IDs and localized URLs, or article URLs/slugs from the selected source. Legacy articleUrl is also accepted. |
| `locale` | string | no |  | Article language. Decrypt supports en, es, fr, ar and zh-hans; other sources publish English content (selecting another locale with a non-Decrypt source returns a clear message). |
| `dateRangeFrom` | string | no |  | Only articles published on or after this date (YYYY-MM-DD). Server-side on Decrypt and WordPress sources; filtered on the recent feed window for RSS-only outlets. |
| `dateRangeTo` | string | no |  | Only articles published on or before this date (YYYY-MM-DD). Server-side on Decrypt and WordPress sources; filtered on the recent feed window for RSS-only outlets. |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "source": "decrypt",
  "searchQuery": "bitcoin",
  "category": "news",
  "articleIds": [
    "375656"
  ],
  "locale": "en",
  "maxItems": 25,
  "proxyConfiguration": {
    "useApifyProxy": false
  },
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.3.1:

| Field | Label |
|---|---|
| `title` | Title |
| `authors` | Authors |
| `category` | Category |
| `publishedAt` | Published At |
| `readingTimeMinutes` | Reading Time Minutes |
| `wordCount` | Word Count |
| `source` | Source |
| `url` | Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/decrypt-crypto-news-finder-by-category-and-keyword.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
