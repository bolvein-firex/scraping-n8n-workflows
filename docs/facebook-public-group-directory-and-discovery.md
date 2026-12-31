# Facebook Public Group Directory & Discovery: free n8n workflow

A free n8n workflow that runs the [Facebook Public Group Directory & Discovery](https://apify.com/xyrelith-data/fb-group-directory-scraper) Apify Actor and returns `groupName`, `memberCount`, `postsLastMonth`, `groupUrl`, `searchKeyword` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Facebook public group directory
- Platform: Facebook
- Workflow file: [workflows/facebook-public-group-directory-and-discovery.json](../workflows/facebook-public-group-directory-and-discovery.json) (import link: `https://scraperfinder.com/n8n/facebook-public-group-directory-and-discovery.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/facebook-public-group-directory-and-discovery/
- Actor: https://apify.com/xyrelith-data/fb-group-directory-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/facebook-public-group-directory-and-discovery/

## What it does

Find public Facebook groups by keyword or location and enrich each one from its public About page: exact member count, posts today and last month, creation date, privacy, rules, description, location tags and contact links. Cookieless, no login, automatic proxy.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `searchQueries` | array | no | [] | One keyword or topic per line. Each query is searched with public web indexes restricted to Facebook group URLs, then every candidate is checked against its public About page. |
| `groupUrls` | array | no | [] | Direct group URLs, vanity URLs, numeric group IDs, share links or Facebook group-search URLs. These are enriched even when no keyword is given. |
| `location` | string | no |  | Optional city, country or region appended to every search keyword. Example: `Miami` or `Kenya`. |
| `maxResults` | integer | no | 100 | Hard cap on the number of enriched group rows returned by the whole run. |
| `maxGroupsPerKeyword` | integer | no | 50 | Stop enriching candidates for a keyword after this many matching groups. |
| `maxSearchPages` | integer | no | 2 | How many public web-index pages to read for each keyword (1-5). One page is usually enough; more pages widen the candidate pool. |
| `discoverySources` | array | no | ["duckduckgo","bing","yahoo","facebook_catalog","slug_guess"] | Which public discovery sources to use: `duckduckgo`, `bing`, `yahoo`, `facebook_catalog` (public Facebook category pages) or `slug_guess` (direct validation of likely group slugs). |
| `privacy` | string | no | any | Keep any group, only public groups, or only private groups. Private groups expose their public About page; only their posts are hidden. |
| `minMemberCount` | integer | no | 0 | Drop groups below this exact member count. Set 0 to keep every group. |
| `minPostsLastMonth` | integer | no | 0 | Drop groups with fewer posts in the last month than this. Set 0 to keep every group. |
| `requireKeywordMatch` | boolean | no | true | Keep only groups whose name, description, rules, tags or locations contain every word of the search keyword. Turn this off for broader discovery. |
| `mustContainKeyword` | string | no |  | Extra phrase that must appear in the group name, description, rules, tags or locations. Leave empty to skip this check. |

1 more optional field on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "python developers"
  ],
  "maxResults": 25,
  "maxGroupsPerKeyword": 1,
  "maxSearchPages": 1,
  "discoverySources": [
    "duckduckgo",
    "bing",
    "slug_guess"
  ],
  "privacy": "public",
  "rehostImages": false,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxResults` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.9:

| Field | Label |
|---|---|
| `groupName` | Group |
| `memberCount` | Members |
| `postsLastMonth` | Posts / month |
| `privacyType` | Privacy |
| `visibilityType` | Visibility |
| `groupUrl` | URL |
| `searchKeyword` | Keyword |
| `discoverySource` | Source |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/facebook-public-group-directory-and-discovery.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
