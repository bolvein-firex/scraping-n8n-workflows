# Any News Site Article Extractor: free n8n workflow

A free n8n workflow that runs the [Any News Site Article Extractor](https://apify.com/vexaloom-labs/any-news-site-article-extractor) Apify Actor and returns `articleUrl`, `articleTitle`, `articleAuthors`, `articlePublishDate`, `articleModifiedDate` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Any news site article scraper
- Platform: Any
- Workflow file: [workflows/any-news-site-article-extractor.json](../workflows/any-news-site-article-extractor.json) (import link: `https://scraperfinder.com/n8n/any-news-site-article-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/any-news-site-article-extractor/
- Actor: https://apify.com/vexaloom-labs/any-news-site-article-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/any-news-site-article-extractor/

## Watch the Short

- [Turn security news into a keyword sheet](https://www.youtube.com/shorts/FZq-57jyLMk)

## What it does

Point this actor at a news website's homepage and get back structured articles: title, authors, publish date, full body text, top image, keywords and a short summary, with keyword and minimum-length filtering.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `articleUrls` | array | no |  | Paste one or more article URLs to extract directly. Any news site works, and no discovery is needed. When both this and News website URL are set, these URLs are processed first. |
| `websiteUrl` | string | no |  | Homepage, section page, or newsroom URL to discover articles from. The actor reads the site's sitemaps first (including robots.txt entries and gzipped sitemaps) and falls back to… |
| `maxArticles` | integer | no | 20 | Hard cap on the number of articles returned across all input URLs. |
| `keywordFilter` | string | no |  | Boolean expression applied to each article's title and body. Supports AND, OR, NOT and parentheses, case-insensitive. |
| `minWordCount` | integer | no | 100 | Drop articles whose extracted body text is shorter than this. |
| `concurrency` | integer | no | 5 | Number of articles fetched in parallel. Higher is faster but more likely to trigger rate limits on small sites. |
| `extractKeywords` | boolean | no | true | Compute the top 10 most frequent content words per article (stopwords removed). |
| `extractSummary` | boolean | no | true | Emit the first three sentences of each article as a summary, with a meta-description fallback. |
| `language` | string | no | auto | Language hint for the articles. Use `auto` to detect from site metadata. An explicit language also filters out articles that declare a different one. |
| `autoProxyFallback` | boolean | no | true | When a direct datacenter-IP fetch is blocked (0 candidates or 0 extracted articles), retry the same requests once through Apify residential proxy. |

Starter input (edit it in **Configure input**):

```json
{
  "websiteUrl": "https://techcrunch.com",
  "maxArticles": 1
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `articleUrl` | URL |
| `articleTitle` | Title |
| `articleAuthors` | Authors |
| `articlePublishDate` | Published |
| `articleModifiedDate` | Modified |
| `articleSection` | Section |
| `articleWordCount` | Words |
| `articleTopImage` | Top image |
| `articleLanguage` | Language |
| `articleKeywords` | Keywords |
| `articleSummary` | Summary |
| `sourceDomain` | Source |
| `articleCanonicalUrl` | Canonical URL |
| `articleDescription` | Description |
| `articleImages` | Images |
| `articleSiteName` | Site name |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/any-news-site-article-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
