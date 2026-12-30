# Google Forums Search with Discourse & BiggerPockets Threads: free n8n workflow

A free n8n workflow that runs the [Google Forums Search with Discourse & BiggerPockets Threads](https://apify.com/xyrelith-data/google-forums-scraper) Apify Actor and returns `source`, `title`, `platform`, `community`, `commentCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google forums search
- Platform: Google
- Workflow file: [workflows/google-forums-search-with-discourse-and-biggerpockets-threads.json](../workflows/google-forums-search-with-discourse-and-biggerpockets-threads.json) (import link: `https://scraperfinder.com/n8n/google-forums-search-with-discourse-and-biggerpockets-threads.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-forums-search-with-discourse-and-biggerpockets-threads/
- Actor: https://apify.com/xyrelith-data/google-forums-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-forums-search-with-discourse-and-biggerpockets-threads/

## What it does

Search Google's Forums tab for community threads, then pull topics, posts, authors, dates and engagement counts from BiggerPockets, any Discourse forum, Hacker News, Stack Exchange, Lobsters and GitHub Discussions in one dataset.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Where to scrape. Google Forums searches Google's Forums vertical; BiggerPockets scans real-estate forums and topics; Discourse reads any public Discourse forum; Hacker News, Stack… |
| `mode` | string | no | search | What to fetch for the selected source. Forums modes use their source-specific fields below; Google Forums uses `search` and the Google filters. |
| `searchQueries` | array | no | ["best budget mechanical keyboard"] | Keywords or questions to search in Google's Forums tab. Each query is searched separately and duplicate URLs are removed across queries. |
| `countryCode` | string | no | us | Google market (gl) whose forum discussions should be ranked first. |
| `languageCode` | string | no | en | Interface and result language (hl) sent to Google. Use the language your keywords are written in. |
| `resultLanguage` | string | no | any | Optional language restriction for the thread text itself (Google lr). Use any language to let the query decide. |
| `timeRange` | string | no | any | Only return threads Google marks as published or active inside this window. |
| `platform` | string | no | all | Restrict results to one forum platform. Use the site filters field for any other domain. |
| `siteFilters` | array | no | [] | Optional domains to restrict the search to, for example overclock.net or forums.pcgamer.com. Multiple domains are combined with OR and merged with the platform filter. |
| `exactPhrase` | string | no |  | Optional phrase that must appear verbatim in the thread. |
| `excludeTerms` | array | no | [] | Words or phrases to exclude from every search. |
| `safeSearch` | string | no | off | Ask Google to filter explicit results. |

32 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "maxPages": 1,
  "searchQuery": "head of growth",
  "maxCommentsPerTopic": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Thread |
| `platform` | Platform |
| `community` | Community |
| `commentCount` | Comments |
| `answerCount` | Answers |
| `dateText` | Date |
| `url` | URL |
| `forum` | Forum |

The full dataset has 3 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-forums-search-with-discourse-and-biggerpockets-threads.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
