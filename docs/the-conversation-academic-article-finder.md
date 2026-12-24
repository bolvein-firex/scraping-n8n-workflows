# The Conversation Academic Article Finder: free n8n workflow

A free n8n workflow that runs the [The Conversation Academic Article Finder](https://apify.com/nimbryxo-studio/the-conversation-academic-article-finder) Apify Actor and returns `title`, `authors`, `publishedAt`, `section`, `articleUrl` and more as clean, deduped rows for Google Sheets or your next node.

- Job: The conversation academic article
- Platform: The
- Workflow file: [workflows/the-conversation-academic-article-finder.json](../workflows/the-conversation-academic-article-finder.json) (import link: `https://scraperfinder.com/n8n/the-conversation-academic-article-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/the-conversation-academic-article-finder/
- Actor: https://apify.com/nimbryxo-studio/the-conversation-academic-article-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/the-conversation-academic-article-finder/

## Watch the Short

- [Map AI safety coverage from public articles](https://www.youtube.com/shorts/d_ckrRLxNxQ)

## What it does

Find academic-written The Conversation articles by keyword, topic, edition, URL or date. Full detail returns authors, institutions, excerpt, DOI, topic tags, section, dates, image and optional full text; listing mode returns list-page fields.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | latest | Latest reads the newest articles in an edition. Search queries the site. Topic browses one topic. Article URLs scrapes exact links. |
| `searchQuery` | string | no |  | Keyword or phrase for Search by keyword mode, for example climate or public health. Required in that mode; also filters the title and excerpt in Topic mode. |
| `topic` | string | no |  | Topic slug or full topic URL, for example climate-change-27, health, or `https://theconversation.com/topics/politics-245.` |
| `urls` | array | no | [] | Exact The Conversation article links to scrape, for example `https://theconversation.com/example-article-296812.` Used by Scrape article URLs mode. |
| `edition` | string | no | global | Regional edition for Latest, Search and Archive. Topic pages are global. |
| `section` | string | no |  | Optional section for Latest mode, for example health, politics, environment or technology. Leave blank for the edition's main feed. |
| `dateFrom` | string | no |  | Earliest publication date (inclusive), YYYY-MM-DD. Archive mode uses it to choose yearly sitemaps; other modes filter returned records. |
| `dateTo` | string | no |  | Latest publication date (inclusive), YYYY-MM-DD. |
| `detailLevel` | string | no | full | Full fetches each article page and adds authors, roles, topics, section, DOI, word count, image caption and credit, update time and disclosure. |
| `includeArticleText` | boolean | no | false | Add the cleaned article body as articleText. Requires full detail and increases dataset size. |
| `maxItems` | integer | no | 10 | Hard cap on emitted articles. Archive and URL modes can return larger sets. |

Starter input (edit it in **Configure input**):

```json
{
  "detailLevel": "listing",
  "maxItems": 25,
  "mode": "latest",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.2:

| Field | Label |
|---|---|
| `title` | Title |
| `authors` | Authors |
| `publishedAt` | Published At |
| `section` | Section |
| `articleUrl` | Article Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/the-conversation-academic-article-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
