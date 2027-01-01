# TikTok Keyword Suggestion & Hashtag Demand Research: free n8n workflow

A free n8n workflow that runs the [TikTok Keyword Suggestion & Hashtag Demand Research](https://apify.com/xyrelith-data/tiktok-keyword-suggestion-research) Apify Actor and returns `keyword`, `source`, `language`, `ecomIntent`, `hashtagViewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: TikTok keyword suggestion
- Platform: TikTok
- Workflow file: [workflows/tiktok-keyword-suggestion-and-hashtag-demand-research.json](../workflows/tiktok-keyword-suggestion-and-hashtag-demand-research.json) (import link: `https://scraperfinder.com/n8n/tiktok-keyword-suggestion-and-hashtag-demand-research.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/tiktok-keyword-suggestion-and-hashtag-demand-research/
- Actor: https://apify.com/xyrelith-data/tiktok-keyword-suggestion-research
- Agent skill for the same Actor: https://scraperfinder.com/skills/tiktok-keyword-suggestion-and-hashtag-demand-research/

## What it does

Research TikTok search demand from seed keywords: autocomplete suggestions with A-Z, 0-9 and question expansion, the 'Others searched for' related queries, and real hashtag video and view counts for every phrase.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `seeds` | array | yes | ["skincare"] | One or more seed keywords to research. A leading # is ignored. Up to 50 seeds per run. |
| `mode` | string | no | autocomplete | Autocomplete returns the phrases TikTok suggests while typing. Related returns the 'Others searched for' queries. Hashtags returns public hashtag totals for each seed. |
| `expansionMode` | string | no | none | Add modifier queries for each seed: a-z suffixes, 0-9 suffixes, how/what/why/best prefixes, or all of them. |
| `expansionDepth` | integer | no | 0 | Feed discovered suggestions back as new queries. 0 fetches only the seed and modifier queries; 1 adds one recursive level; 2 adds two. |
| `region` | string | no | US | TikTok market code sent with every request. TikTok's public feed may still return globally popular phrases for some seeds. |
| `language` | string | no | all | Keep suggestions in this language (unknown-language rows are kept). Also sent to TikTok as the interface language. Choose Any language to keep every suggestion. |
| `maxKeywords` | integer | no | 100 | Hard cap on saved rows after cross-seed and cross-query de-duplication. |
| `maxSuggestionsPerQuery` | integer | no | 10 | Cap the suggestions kept from each autocomplete or related-search request (TikTok returns at most about 10). |
| `includeSeedKeyword` | boolean | no | false | Keep a row when TikTok echoes the seed keyword back as a suggestion. Off by default so output is new ideas only. |
| `includeHashtagStats` | boolean | no | true | For each suggestion, look up TikTok's public hashtag totals (tag id, video count and view count). Off keeps the run fast and cheap. |
| `minEcommerceIntent` | integer | no | 0 | Keep only suggestions whose TikTok ecom_intent is at least this value: 0 any, 1 some commerce intent, 2 strong commerce intent. |

Starter input (edit it in **Configure input**):

```json
{
  "maxKeywords": 3,
  "maxSuggestionsPerQuery": 10,
  "includeHashtagStats": false,
  "seeds": [
    "skincare"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxSuggestionsPerQuery` = 10, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.5:

| Field | Label |
|---|---|
| `keyword` | Keyword |
| `source` | Source |
| `language` | Language |
| `ecomIntent` | Ecom Intent |
| `hotLevel` | Hot Level |
| `hashtagVideoCount` | Hashtag Video Count |
| `hashtagViewCount` | Hashtag View Count |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/tiktok-keyword-suggestion-and-hashtag-demand-research.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
