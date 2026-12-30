# Onion Directory & Contact Metadata Scraper: free n8n workflow

A free n8n workflow that runs the [Onion Directory & Contact Metadata Scraper](https://apify.com/xyrelith-data/tor-hidden-service-crawler-and-contact-extractor) Apify Actor and returns `name`, `onionUrl`, `categories`, `source`, `status` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Onion directory scraper
- Platform: Onion
- Workflow file: [workflows/onion-directory-and-contact-metadata-scraper.json](../workflows/onion-directory-and-contact-metadata-scraper.json) (import link: `https://scraperfinder.com/n8n/onion-directory-and-contact-metadata-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/onion-directory-and-contact-metadata-scraper/
- Actor: https://apify.com/xyrelith-data/tor-hidden-service-crawler-and-contact-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/onion-directory-and-contact-metadata-scraper/

## What it does

Collect public onion directory and contact metadata from OnionTree, dark.fail and tor.taxi: names, categories, descriptions, PGP contacts, provenance and optional Tor liveness. No page content, credentials or marketplace listings.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | directories | What to collect. `directories` aggregates public onion directory entries; `search` returns Ahmia index-result metadata; `byUrls` reads directory pages you supply. |
| `source` | string | no | onionTree | Directory aggregation source (mode=directories). `all` merges OnionTree, dark.fail and tor.taxi. |
| `categories` | array | no | [] | Keep OnionTree entries matching any selected category (mode=directories). Allowed values: archive, blockchain, blog, chat, dead, defcon, ebook, etherpad, forum, git, hacking… |
| `searchQueries` | array | no | [] | One or more keywords to query against the Ahmia index (mode=search). Each query is one request; result pages are never opened. |
| `maxResultsPerQuery` | integer | no | 20 | Cap on Ahmia rows per query (mode=search). The global maxItems cap still applies. |
| `startUrls` | array | no | [] | Clearnet or v3 onion directory/index pages to read (mode=byUrls). Only entry links and adjacent structured contact links are parsed; linked onion pages are not opened. |
| `maxItems` | integer | no | 100 | Hard cap on records emitted to the dataset. |
| `maxPages` | integer | no | 5 | Maximum directory pages fetched in mode=byUrls. |
| `verifyLiveness` | boolean | no | true | Fetch each unique onion domain once through Tor and fill measured status, HTTP code, page title and check time. |
| `livenessTimeoutSecs` | integer | no | 12 | Per-domain timeout for the optional Tor liveness check. |
| `includeUnreachable` | boolean | no | true | When liveness is enabled, keep entries measured as timeout or unreachable. Applies only when verifyLiveness is true. |
| `extractEmails` | boolean | no | true | Include structured emails from OnionTree PGP user IDs and explicit mailto: links on directory pages. No free-text email mining. |

3 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxResultsPerQuery": 3,
  "maxItems": 25,
  "maxPages": 1,
  "verifyLiveness": false,
  "livenessTimeoutSecs": 8,
  "extractEmails": false,
  "extractPhones": false,
  "extractSocialHandles": false,
  "extractPgpContacts": false,
  "mode": "directories"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `name` | Name |
| `onionUrl` | Onion URL |
| `categories` | Categories |
| `source` | Source |
| `status` | Measured status |
| `description` | Description |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/onion-directory-and-contact-metadata-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
