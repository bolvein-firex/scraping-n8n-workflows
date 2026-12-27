# Paste Site Keyword Leak Finder (Pastebin, Gist & More): free n8n workflow

A free n8n workflow that runs the [Paste Site Keyword Leak Finder (Pastebin, Gist & More)](https://apify.com/vexaloom-labs/paste-site-keyword-leak-finder-pastebin-gist) Apify Actor and returns `source`, `title`, `author`, `postedAt`, `matchedKeyword` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Paste site keyword leak
- Platform: Paste
- Workflow file: [workflows/paste-site-keyword-leak-finder-pastebin-gist-and-more.json](../workflows/paste-site-keyword-leak-finder-pastebin-gist-and-more.json) (import link: `https://scraperfinder.com/n8n/paste-site-keyword-leak-finder-pastebin-gist-and-more.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/paste-site-keyword-leak-finder-pastebin-gist-and-more/
- Actor: https://apify.com/vexaloom-labs/paste-site-keyword-leak-finder-pastebin-gist
- Agent skill for the same Actor: https://scraperfinder.com/skills/paste-site-keyword-leak-finder-pastebin-gist-and-more/

## What it does

Search public Pastebin archives, GitHub Gists, Ideone, Paste.org and paste.gg for keywords such as leaked credentials, API keys, or company names. Get URLs, authors, dates, syntax, views, raw links, and optional full text or regex matches.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchKeywords | Choose how to find public pastes. |
| `searchKeywords` | array | no | [] | Words or phrases to look for in public paste content (mode=searchKeywords). Each keyword is searched independently. |
| `startUrls` | array | no | [] | Direct links to public Pastebin, Gist, Ideone, Paste.org, or paste.gg pastes (mode=byUrls). |
| `sources` | array | no | ["pastebin","gist","ideone","paste_org","paste_gg"] | Which public paste sites to include: pastebin, gist, ideone, paste_org, paste_gg. The default is all five. |
| `maxItems` | integer | no | 50 | Hard limit on the total number of paste records returned. |
| `maxItemsPerSource` | integer | no | 10 | Limit on how many matching pastes or recent pastes are returned from each site. |
| `maxPastesToScan` | integer | no | 250 | How many recent public pastes to inspect per site. Pastebin archive scans are capped at 250 keys per run. |
| `syntaxes` | array | no | [] | Optional Pastebin syntax archives to scan in addition to the main archive. Leave empty for the main archive only. |
| `includeContent` | boolean | no | false | Return the paste text (up to the character limit) in addition to the metadata. Leave off for a smaller dataset. |
| `maxContentChars` | integer | no | 5000 | Character limit for the returned paste text when full text is enabled. |
| `extractPatterns` | array | no | [] | Optional regular expressions to run over paste text. Matches are returned in `regexMatches`; this does not filter results. |

Starter input (edit it in **Configure input**):

```json
{
  "searchKeywords": [
    "test"
  ],
  "sources": [
    "gist"
  ],
  "maxItems": 25,
  "maxItemsPerSource": 3,
  "maxPastesToScan": 10,
  "maxContentChars": 1000,
  "mode": "searchKeywords"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Title |
| `author` | Author |
| `postedAt` | Posted |
| `matchedKeyword` | Keyword |
| `url` | URL |

The full dataset has 28 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/paste-site-keyword-leak-finder-pastebin-gist-and-more.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
