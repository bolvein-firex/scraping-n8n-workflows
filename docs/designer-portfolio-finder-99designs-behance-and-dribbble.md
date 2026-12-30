# Designer Portfolio Finder: 99designs, Behance & Dribbble: free n8n workflow

A free n8n workflow that runs the [Designer Portfolio Finder: 99designs, Behance & Dribbble](https://apify.com/xyrelith-data/99designs-designer-portfolio-and-stats-finder) Apify Actor and returns `source`, `name`, `rating`, `reviewRating`, `reviewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Designer portfolio
- Platform: 99designs
- Workflow file: [workflows/designer-portfolio-finder-99designs-behance-and-dribbble.json](../workflows/designer-portfolio-finder-99designs-behance-and-dribbble.json) (import link: `https://scraperfinder.com/n8n/designer-portfolio-finder-99designs-behance-and-dribbble.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/designer-portfolio-finder-99designs-behance-and-dribbble/
- Actor: https://apify.com/xyrelith-data/99designs-designer-portfolio-and-stats-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/designer-portfolio-finder-99designs-behance-and-dribbble/

## What it does

Find freelance designers on 99designs, DesignCrowd, Behance, Dribbble, Designhill and Carbonmade by keyword, category, country or profile. Get portfolio stats, ratings, contest records, followers, skills and availability.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | browse | Search designers (browse), open exact profiles (profiles), search projects or shots (projectSearch), read exact project URLs (projectByUrl), list trending work (trendingProjects)… |
| `source` | string | no | 99designs | Choose the design platform to scrape. Existing 99designs tasks keep working with the default. Use auto to route pasted profile or project URLs to their source. |
| `searchQuery` | string | no |  | Keyword for designer or project search (browse, projectSearch, trendingProjects). Legacy query and keyword keys are mapped in code. |
| `categories` | array | no | [] | Filter by design categories. Bare values are 99designs categories; prefixed values (designcrowd:, behance:, designhill:, carbonmade:) target the matching source. |
| `tools` | array | no | [] | Filter Behance projects by the software tools used. Leave empty for all tools. |
| `tag` | string | no |  | Dribbble tag slug used by mode=byCategory on Dribbble, such as branding or web-design. Legacy dribbbleTag is mapped in code. |
| `country` | string | no | Any | Keep designers from this country. Any leaves the country filter off. |
| `designerLevels` | array | no | [] | Only include designers at these experience levels (mode=browse). Leave empty for all levels. |
| `languages` | array | no | [] | Only include designers who speak these languages (mode=browse). Leave empty for all languages. |
| `industries` | array | no | [] | Only include designers with portfolio work in these industries (mode=browse). Leave empty for every industry. |
| `certifications` | array | no | [] | Only include designers who hold these 99designs certifications (mode=browse). Leave empty for all certifications. |
| `profileUrls` | array | no | [] | Designer profile URLs, usernames, slugs or numeric IDs (mode=profiles). Legacy usernames keys are mapped in code. |

10 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "logo",
  "maxItems": 25,
  "mode": "browse"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `name` | Name |
| `displayName` | Display Name |
| `username` | Username |
| `level` | Level |
| `country` | Country |
| `rating` | Rating |
| `reviewRating` | Review Rating |
| `reviewCount` | Review Count |
| `followersCount` | Followers Count |
| `projectsCompleted` | Projects Completed |
| `contestsWon` | Contests Won |
| `earningsUsd` | Earnings Usd |
| `isAvailable` | Is Available |
| `url` | Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/designer-portfolio-finder-99designs-behance-and-dribbble.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
