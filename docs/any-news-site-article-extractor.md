# Any News Site Article Extractor: Slashdot, Dezeen & More: free n8n workflow

A free n8n workflow that runs the [Any News Site Article Extractor: Slashdot, Dezeen & More](https://apify.com/vexaloom-labs/any-news-site-article-extractor) Apify Actor and returns `source`, `articleUrl`, `articleTitle`, `articleAuthors`, `articlePublishDate` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Any news site article scraper
- Platform: Any
- Workflow file: [workflows/any-news-site-article-extractor.json](../workflows/any-news-site-article-extractor.json) (import link: `https://scraperfinder.com/n8n/any-news-site-article-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/any-news-site-article-extractor/
- Actor: https://apify.com/vexaloom-labs/any-news-site-article-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/any-news-site-article-extractor/

## Watch the Short

- [Turn security news into a keyword sheet](https://www.youtube.com/shorts/FZq-57jyLMk)

## What it does

Pull full articles from any news website by URL, homepage or RSS/Atom feed, or use ready presets for Dezeen design news, Slashdot tech stories, spaceflight coverage and Dev.to. Get headlines, authors, dates, body text, images, tags, comment counts and summaries.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `articleUrls` | array | no |  | Paste one or more article URLs to extract directly. Any news site works, and no discovery is needed. When both this and News website URL are set, these URLs are processed first. |
| `websiteUrl` | string | no |  | Homepage, section page, newsroom URL, or feed URL to discover articles from. Known preset hosts (dezeen.com, slashdot.org, dev.to) and RSS/Atom feed URLs are auto-detected when… |
| `feedUrls` | array | no |  | One or more public RSS 2.0 or Atom feed URLs. Each feed entry is resolved to its article page and extracted with the full-article cascade. |
| `source` | string | no | auto | Which source to use. Auto detects known preset website hosts/feeds and otherwise runs generic any-site extraction; articleUrls use the generic extractor. |
| `mode` | string | no | auto | What to fetch. Auto infers from the source and provided URLs. Discover and Direct are the two generic any-site paths. |
| `searchQuery` | string | no |  | Keyword or phrase for Search mode: Dezeen search, Spaceflight News full-text search, Dev.to search, Slashdot list search, or RSS entry search. |
| `category` | string | no |  | Filter Dezeen posts to a category. Required for mode=byCategory; narrows latest and search too. |
| `tag` | string | no |  | Tag filter. On Dezeen this is a tag slug such as sustainability, housing, or concrete (resolved to a WordPress tag). On Dev.to it is a single tag such as javascript or webdev. |
| `sections` | array | no | [] | Filter Slashdot stories to one or more live section subdomains. Leave empty for the main firehose (all sections). Use only lowercase section names from the dropdown. |
| `newsSite` | string | no |  | Filter Spaceflight News results to a publication name such as NASA, SpaceNews, or NASASpaceFlight. Leave blank for all publications. |
| `featuredOnly` | boolean | no | false | Return only editor-featured Spaceflight News items. |
| `dateFrom` | string | no |  | Only include articles published on or after this date. Works across all sources; an inverted range (dateFrom after dateTo) returns a clear diagnostic instead of data. |

11 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "websiteUrl": "https://techcrunch.com",
  "maxArticles": 1,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `source` | Source |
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
| `sourceDomain` | Domain |
| `articleCanonicalUrl` | Canonical URL |
| `articleDescription` | Description |
| `articleImages` | Images |
| `articleSiteName` | Site name |

The full dataset has 3 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/any-news-site-article-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
