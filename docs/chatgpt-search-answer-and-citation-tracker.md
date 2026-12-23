# ChatGPT Search Answer & Citation Tracker: free n8n workflow

A free n8n workflow that runs the [ChatGPT Search Answer & Citation Tracker](https://apify.com/xyrelith-data/chatgpt-search-scraper) Apify Actor and returns `prompt`, `status`, `answerText`, `webSearchTriggered`, `citedDomains` and more as clean, deduped rows for Google Sheets or your next node.

- Job: ChatGPT search answer
- Platform: ChatGPT
- Workflow file: [workflows/chatgpt-search-answer-and-citation-tracker.json](../workflows/chatgpt-search-answer-and-citation-tracker.json) (import link: `https://scraperfinder.com/n8n/chatgpt-search-answer-and-citation-tracker.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/chatgpt-search-answer-and-citation-tracker/
- Actor: https://apify.com/xyrelith-data/chatgpt-search-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/chatgpt-search-answer-and-citation-tracker/

## Watch the Short

- [Keep cited security research in one sheet](https://www.youtube.com/shorts/iaan2PmjlVg)

## What it does

Ask ChatGPT prompts with live web search and get the answer, every cited source, claim-level citations, product cards, entities, brand mentions with sentiment, follow-ups and honest per-prompt statuses.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `prompts` | array | yes |  | The questions to ask ChatGPT. Each prompt is one fresh chat in answers mode, or one turn in conversation mode. |
| `mode` | string | no | answers | Ask each prompt in its own fresh chat, or keep all prompts in one conversation. |
| `followUpPrompt` | string | no |  | Optional follow-up asked in the same chat. In answers mode it is asked after every prompt; in conversation mode it is added as the last turn. |
| `maxItems` | integer | no | 3 | Maximum number of prompts (or conversation turns) to process. |
| `forceWebSearch` | boolean | no | true | Turn ChatGPT's web search on for every prompt. The row still reports whether a search actually ran. |
| `trackBrands` | array | no |  | Brand names or domains (for example HubSpot or salesforce.com). Each row reports whether each one is mentioned, how early, whether its site is cited, and a simple sentiment. |
| `language` | string | no | auto | Ask ChatGPT to answer in this language. The exact prompt sent is recorded in promptSent. |
| `marketHint` | string | no |  | Optional country or region to ask ChatGPT to use for local sources and prices (for example Germany or India). Recorded in promptSent. |
| `includeSearchResults` | boolean | no | true | Include the pages ChatGPT read, not only the pages it cited. |
| `stripUtm` | boolean | no | true | Remove utm_source=chatgpt.com from source URLs. |
| `responseTimeoutSecs` | integer | no | 120 | How long to wait for each answer before marking the row TIMEOUT. |
| `retries` | integer | no | 1 | How many times to retry a prompt that times out or returns no answer. |

1 more optional field on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "prompts": [
    "best running shoes for marathon training"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.5:

| Field | Label |
|---|---|
| `prompt` | Prompt |
| `status` | Status |
| `answerText` | Answer Text |
| `webSearchTriggered` | Web Search Triggered |
| `citedDomains` | Cited Domains |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/chatgpt-search-answer-and-citation-tracker.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
