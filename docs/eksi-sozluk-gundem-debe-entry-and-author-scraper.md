# Ekşi Sözlük Gündem, DEBE, Entry & Author Scraper: free n8n workflow

A free n8n workflow that runs the [Ekşi Sözlük Gündem, DEBE, Entry & Author Scraper](https://apify.com/crawlyth-forge/eksi-sozluk-scraper) Apify Actor and returns `title`, `topicTitle`, `authorNick`, `favoriteCount`, `createdAt` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Ekşi sözlük gündem, DEBE, entry scraper
- Platform: Ekşi
- Workflow file: [workflows/eksi-sozluk-gundem-debe-entry-and-author-scraper.json](../workflows/eksi-sozluk-gundem-debe-entry-and-author-scraper.json) (import link: `https://scraperfinder.com/n8n/eksi-sozluk-gundem-debe-entry-and-author-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/eksi-sozluk-gundem-debe-entry-and-author-scraper/
- Actor: https://apify.com/crawlyth-forge/eksi-sozluk-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/eksi-sozluk-gundem-debe-entry-and-author-scraper/

## What it does

Collect Ekşi Sözlük trending and today topics, DEBE picks, topic entries, search results and author profiles without a login. Returns Turkish text, authors, favorite counts, dates, badge and profile data.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | trending | Pick a ready-made collection or paste links in the URL mode. |
| `startUrls` | array | no | [] | Topic, entry, author, gündem, DEBE or search URLs when mode is “Mixed list”. Plain text is looked up as a topic title, #123 as an entry and @nick as an author. |
| `topicInputs` | array | no | [] | Topic links such as eksisozluk.com/python--109286, numeric topic IDs, or exact titles. Used by the topic mode. |
| `entryInputs` | array | no | [] | Entry links such as eksisozluk.com/entry/188186761, or entry numbers. Used by the entry mode. |
| `authorInputs` | array | no | [] | Author nicknames such as ssg, or profile links such as eksisozluk.com/biri/ssg. Used by the author mode. |
| `searchQueries` | array | no | [] | Words to look for in topic titles. A search-result URL is also accepted and keeps its options. Used by the search mode. |
| `searchSort` | string | no | relevance | How matching topics are ordered: best match, A to Z, or most entries first. |
| `searchNiceOnly` | boolean | no | false | Keep matching topics only when they contain highly rated entries (the site's “güzelinden olsun” option). |
| `entrySort` | string | no | newest | Newest first for monitoring, oldest first for history, or most favorited first. “Most favorited” scans up to the page limit below and sorts by favorite count. |
| `sortScanPages` | integer | no | 50 | When sorting by favorite count, how many pages of a topic or author to scan before ranking. Higher values are more accurate but slower. |
| `dateFrom` | string | no |  | Optional start date in YYYY-MM-DD format. Applies to entries, not to topic rows. |
| `dateTo` | string | no |  | Optional end date in YYYY-MM-DD format, inclusive. Applies to entries, not to topic rows. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "topic",
  "topicInputs": [
    "python--109286"
  ],
  "maxEntriesPerTopic": 2,
  "maxPages": 1,
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.4:

| Field | Label |
|---|---|
| `title` | Title |
| `topicTitle` | Topic Title |
| `authorNick` | Author Nick |
| `favoriteCount` | Favorite Count |
| `createdAt` | Created At |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/eksi-sozluk-gundem-debe-entry-and-author-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
