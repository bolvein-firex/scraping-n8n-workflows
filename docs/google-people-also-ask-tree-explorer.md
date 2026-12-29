# Google People Also Ask Tree Explorer: free n8n workflow

A free n8n workflow that runs the [Google People Also Ask Tree Explorer](https://apify.com/crawlyth-forge/google-paa-tree) Apify Actor and returns `seed`, `question`, `depth`, `parentQuestion`, `answerSourceDomain` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google people also ask tree explorer
- Platform: Google
- Workflow file: [workflows/google-people-also-ask-tree-explorer.json](../workflows/google-people-also-ask-tree-explorer.json) (import link: `https://scraperfinder.com/n8n/google-people-also-ask-tree-explorer.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-people-also-ask-tree-explorer/
- Actor: https://apify.com/crawlyth-forge/google-paa-tree
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-people-also-ask-tree-explorer/

## What it does

Expand Google's People Also Ask box into a recursive question tree. Enter seed keywords and get every question, parent, depth, answer snippet and answering domain per level, plus a nested tree and per-seed clusters for SEO and content research.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `seedKeywords` | array | yes |  | Topics or questions to start each tree from, e.g. "what is seo", "best crm for small business". One tree is built per seed. |
| `country` | string | no | us | Market to search from. People Also Ask questions and answers vary by country. |
| `language` | string | no | en | Interface and result language. Match the language of your seed keywords for the richest boxes. |
| `device` | string | no | desktop | Desktop and mobile can show different questions and orderings. Pick the one your audience uses. |
| `depth` | integer | no | 2 | How many question layers to expand below each seed. 1 keeps only the first People Also Ask questions; 4 follows the tree four levels deep. |
| `maxQuestionsPerSeed` | integer | no | 30 | Stop expanding a seed after this many unique questions. Keeps large or ambiguous topics from running away. |
| `includeAnswers` | boolean | no | true | Add the best available answer snippet, source title, source URL and domain for every question. Uses the same search request, so it does not add cost. |
| `includeRelatedSearches` | boolean | no | true | Add Google's related searches to each seed's tree record. Uses the same search request. |

Starter input (edit it in **Configure input**):

```json
{
  "seedKeywords": [
    "what is seo"
  ],
  "depth": 1,
  "maxQuestionsPerSeed": 2,
  "includeRelatedSearches": false
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 1.0.6:

| Field | Label |
|---|---|
| `seed` | Seed |
| `question` | Question |
| `depth` | Depth |
| `parentQuestion` | Parent Question |
| `answerSourceDomain` | Answer Source Domain |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-people-also-ask-tree-explorer.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
