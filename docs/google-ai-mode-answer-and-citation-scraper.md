# Google AI Mode Answer & Citation Scraper: free n8n workflow

A free n8n workflow that runs the [Google AI Mode Answer & Citation Scraper](https://apify.com/xyrelith-data/google-ai-mode-scraper) Apify Actor and returns `prompt`, `countryCode`, `languageCode`, `answerText`, `citations` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google AI mode answer scraper
- Platform: Google
- Workflow file: [workflows/google-ai-mode-answer-and-citation-scraper.json](../workflows/google-ai-mode-answer-and-citation-scraper.json) (import link: `https://scraperfinder.com/n8n/google-ai-mode-answer-and-citation-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-ai-mode-answer-and-citation-scraper/
- Actor: https://apify.com/xyrelith-data/google-ai-mode-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-ai-mode-answer-and-citation-scraper/

## What it does

Run prompts through Google AI Mode (udm=50) in any country and language and export each answer as text and markdown with its cited sources, inline citation groups, product and place cards, follow-up questions and brand or domain visibility scores.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `prompts` | array | yes |  | Questions or search prompts to ask Google AI Mode. Each prompt is asked once per selected country. |
| `countries` | array | no | ["us"] | Countries whose Google market (gl) the answers should reflect. Select one or more; each prompt is asked once per country. |
| `languageCode` | string | no | en | Language of the Google interface and of the AI Mode answer (hl). Pick the language your prompts are written in. |
| `brands` | array | no | [] | Optional brand names. For each one the actor reports whether the AI Mode answer mentions it, how many times, where it first appears and whether it is cited as a source. |
| `domains` | array | no | [] | Optional website domains (for example example.com). For each one the actor reports whether the answer mentions it and whether it appears among the cited sources. |
| `includeProductCards` | boolean | no | true | Extract the product cards Google shows inside the answer (name, price, merchant, rating, review count and key specs). |
| `includePlaceCards` | boolean | no | true | Extract local place cards when Google shows them in the answer. |
| `includeFollowUpQuestions` | boolean | no | true | Extract the follow-up questions Google suggests below the answer. |
| `includeMarkdown` | boolean | no | true | Also save the answer as markdown, keeping headings, lists, tables and inline citation markers. |
| `maxItems` | integer | no | 100 | Stop after this many answers. Each prompt and country pair produces one answer. |

Starter input (edit it in **Configure input**):

```json
{
  "prompts": [
    "best running shoes for flat feet"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 0.1.7:

| Field | Label |
|---|---|
| `prompt` | Prompt |
| `countryCode` | Country |
| `languageCode` | Language |
| `answerText` | Answer |
| `citations` | Citations |
| `citationGroups` | Citation groups |
| `products` | Product cards |
| `followUpQuestions` | Follow-ups |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-ai-mode-answer-and-citation-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
