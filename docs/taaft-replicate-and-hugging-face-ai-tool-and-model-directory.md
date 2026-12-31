# TAAFT, Replicate & Hugging Face AI Tool and Model Directory: free n8n workflow

A free n8n workflow that runs the [TAAFT, Replicate & Hugging Face AI Tool and Model Directory](https://apify.com/crawlyth-forge/taaft-ai-tool-directory-and-leaderboard-scraper) Apify Actor and returns `source`, `name`, `category`, `pricingSummary`, `averageRating` and more as clean, deduped rows for Google Sheets or your next node.

- Job: TAAFT, replicate
- Platform: TAAFT,
- Workflow file: [workflows/taaft-replicate-and-hugging-face-ai-tool-and-model-directory.json](../workflows/taaft-replicate-and-hugging-face-ai-tool-and-model-directory.json) (import link: `https://scraperfinder.com/n8n/taaft-replicate-and-hugging-face-ai-tool-and-model-directory.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/taaft-replicate-and-hugging-face-ai-tool-and-model-directory/
- Actor: https://apify.com/crawlyth-forge/taaft-ai-tool-directory-and-leaderboard-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/taaft-replicate-and-hugging-face-ai-tool-and-model-directory/

## What it does

Search AI tools and models across There's An AI For That, Replicate, Hugging Face, OpenRouter, Ollama and Future Tools. Get keywords, categories, leaderboards, creators, pricing, run counts, downloads, context windows, versions and profiles.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | category | Which listing or lookup to run. Not every mode applies to every source; see each field's description. |
| `source` | string | no | auto | Which site/catalog to scrape. `auto` uses the legacy TAAFT key when present, detects the source from pasted `urls`, or otherwise defaults to TAAFT. |
| `searchQuery` | string | no | image generator | Keyword or phrase to search for. Used by mode=search across every source (TAAFT, Replicate, Hugging Face, OpenRouter, Ollama, Future Tools); legacy keys `query`, `searchQueries`… |
| `urls` | array | no |  | One or more page URLs to look up directly: TAAFT `/ai//`, Replicate `owner/model`, Hugging Face repo pages, OpenRouter model pages, Ollama `/library/`, or Future Tools `/tools/`. |
| `categorySlug` | string | no | writing | AI tool category/task to browse. Pick `Custom / other category slug` and fill `customCategorySlug` below to use any of the site's 1000+ granular task slugs not listed here. |
| `customCategorySlug` | string | no |  | Exact category slug from a theresanaiforthat.com URL, e.g. `text-to-speech` from `theresanaiforthat.com/task/text-to-speech/`. |
| `sortBy` | string | no | default | How to order tools within the chosen category. Only applies to mode=category. |
| `searchSort` | string | no | default | How to order keyword search results. `sota` is TAAFT's state-of-the-art ranking. |
| `companySlug` | string | no | nvidia | Maker/company slug from a theresanaiforthat.com URL, e.g. `nvidia` from `theresanaiforthat.com/company/nvidia/`. |
| `listUrl` | string | no | `https://theresanaiforthat.com/@ytdescriptionextractor/saved-for-later/` | URL of a user-curated tool list/collection page, e.g. `https://theresanaiforthat.com/@ytdescriptionextractor/saved-for-later/` (a bare `@user/list-slug` path also works). |
| `leaderboardYear` | string | no | current | Which yearly cohort of the AI Tool Rankings leaderboard to fetch. `current` always tracks whatever year theresanaiforthat.com/leaderboard/ currently shows (its default). |
| `miniToolsSort` | string | no | all | Which ranking of the free, embedded Mini Tools (in-site AI generators under `/@user//`) to browse. |

32 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "ownerName": "black-forest-labs",
  "modelIds": [
    "black-forest-labs/flux-dev"
  ],
  "maxItems": 25,
  "mode": "category"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `name` | Name |
| `category` | Category |
| `pricingSummary` | Pricing Summary |
| `runCount` | Run Count |
| `downloads` | Downloads |
| `upvotes` | Upvotes |
| `averageRating` | Average Rating |
| `toolUrl` | Tool Url |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/taaft-replicate-and-hugging-face-ai-tool-and-model-directory.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
