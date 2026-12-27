# Website Crawler to Markdown with SEO Metadata & Tech Stack: free n8n workflow

A free n8n workflow that runs the [Website Crawler to Markdown with SEO Metadata & Tech Stack](https://apify.com/vexaloom-labs/domain-scoped-site-crawler-for-markdown-datasets) Apify Actor and returns `url`, `title`, `depth`, `wordCount`, `httpStatusCode` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Website to markdown scraper
- Platform: Website
- Workflow file: [workflows/domain-scoped-site-crawler-for-markdown-datasets.json](../workflows/domain-scoped-site-crawler-for-markdown-datasets.json) (import link: `https://scraperfinder.com/n8n/domain-scoped-site-crawler-for-markdown-datasets.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/domain-scoped-site-crawler-for-markdown-datasets/
- Actor: https://apify.com/vexaloom-labs/domain-scoped-site-crawler-for-markdown-datasets
- Agent skill for the same Actor: https://scraperfinder.com/skills/domain-scoped-site-crawler-for-markdown-datasets/

## What it does

Crawl any website within its domain and get clean Markdown, text or HTML per page with title, author, dates, links and images, plus meta tags, structured data, headings, on-page SEO scores and detected technologies for each page.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `startUrls` | array | no |  | One or more URLs to start crawling from. The crawler follows links found on these pages and stays on the domain of the first start URL. |
| `maxCrawlDepth` | integer | no | 10 | How many links deep to follow from the start URLs. 0 means only the start URLs are crawled. |
| `maxCrawlPages` | integer | no | 20 | Maximum number of pages (and files) to store. The crawl stops when this limit is reached. |
| `useSitemaps` | boolean | no | false | Look for sitemaps (from robots.txt and /sitemap.xml) and enqueue the URLs they list. Finds pages that are not linked from the start URLs. |
| `useLlmsTxt` | boolean | no | false | Look for /llms.txt at the start URL domains and enqueue the files listed there (common on documentation sites). |
| `useFeeds` | boolean | no | false | Discover RSS and Atom feeds (from page meta links and common feed paths) and enqueue their entries as pages. Feed URLs passed as start URLs are parsed too. |
| `useWordPressApi` | boolean | no | false | When the site exposes a public WordPress REST API (/wp-json/wp/v2), fetch recent posts and pages with their full rendered content, authors, dates and featured images as records. |
| `useWaybackFallback` | boolean | no | false | If a page cannot be fetched or is blocked or returns an error, try the Internet Archive Wayback Machine snapshot and store it with source wayback. |
| `respectRobotsTxtFile` | boolean | no | true | Skip discovered pages that the site's robots.txt disallows. Start URLs are always crawled. |
| `crawlOnlyPagesChangedSince` | string | no |  | Optional date (YYYY-MM-DD or full ISO date-time). Crawls only pages that may have changed since then and outputs a delta. Leave empty to crawl everything. |
| `includeUrlGlobs` | array | no | [] | Only crawl discovered URLs matching these glob patterns (e.g. `https://example.com/docs/*`). Leave empty to allow everything on the domain. |
| `excludeUrlGlobs` | array | no | [] | Skip discovered URLs matching any of these glob patterns (e.g. *login*, *.pdf). |

21 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "startUrls": [
    {
      "url": "https://docs.apify.com"
    }
  ],
  "maxCrawlDepth": 1,
  "maxCrawlPages": 3
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 1.1.2:

| Field | Label |
|---|---|
| `url` | URL |
| `title` | Title |
| `depth` | Depth |
| `wordCount` | Words |
| `httpStatusCode` | Status |
| `source` | Source |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/domain-scoped-site-crawler-for-markdown-datasets.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
