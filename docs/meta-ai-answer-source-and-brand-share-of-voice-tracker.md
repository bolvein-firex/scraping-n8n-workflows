# Meta AI Answer, Source & Brand Share-of-Voice Tracker: free n8n workflow

A free n8n workflow that runs the [Meta AI Answer, Source & Brand Share-of-Voice Tracker](https://apify.com/crawlyth-forge/meta-ai-brand-visibility) Apify Actor and returns `prompt`, `locale`, `status`, `answerWordCount`, `citedDomains` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Meta AI answer, source
- Platform: Meta
- Workflow file: [workflows/meta-ai-answer-source-and-brand-share-of-voice-tracker.json](../workflows/meta-ai-answer-source-and-brand-share-of-voice-tracker.json) (import link: `https://scraperfinder.com/n8n/meta-ai-answer-source-and-brand-share-of-voice-tracker.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/meta-ai-answer-source-and-brand-share-of-voice-tracker/
- Actor: https://apify.com/crawlyth-forge/meta-ai-brand-visibility
- Agent skill for the same Actor: https://scraperfinder.com/skills/meta-ai-answer-source-and-brand-share-of-voice-tracker/

## What it does

Ask Meta AI logged-out prompts and capture the full answer, cited sources, shopping and Marketplace cards, place picks, brand mentions and share of voice across prompts and locales.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | prompts | `prompts` asks each prompt in your list. `brand` builds prompts from your brand, category and competitors with the templates you provide. |
| `prompts` | array | no |  | Questions to ask Meta AI. Each prompt runs in a fresh chat. Meta AI declines many `best ` shopping prompts, so question-style prompts get answers more reliably. |
| `brand` | string | no |  | Brand to track in brand mode, for example `Brooks`. The brand is added to the tracked brands automatically. |
| `category` | string | no |  | Product or service category used to render the brand prompt templates, for example `running shoes`. |
| `competitors` | array | no | [] | Competitor names to track and to use in the `{competitor}` prompt template. `Name \| domain.com` is also accepted. |
| `trackedBrands` | array | no | [] | Brand names such as `Brooks` or domains such as `brooksrunning.com`. `Name \| domain.com` is also accepted. |
| `promptTemplates` | array | no | [] | Templates rendered with `{brand}`, `{category}` and `{competitor}`. Leave empty for the built-in question-style templates. |
| `locale` | string | no | en_US | Meta AI interface locale. It changes the interface language and the regional source mix; in prompt-locale matrices use `locales`. |
| `locales` | array | no | [] | Run every prompt once per locale in this list. When empty, the single `locale` is used. Each item is a Meta AI locale code such as `en_US`, `es_ES` or `ja_JP`. |
| `maxItems` | integer | no | 5 | Hard cap on prompt-locale answer rows. The optional summary row is extra. |
| `runLabel` | string | no |  | Optional label written to every row so repeated runs can be compared over time, for example `2026-11-28 baseline`. |
| `retryBlockedPrompts` | boolean | no | true | Meta AI declines some shopping prompts with a security-policy message. When on, the actor retries once with the same request phrased as a question and records the prompt actually… |

5 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "prompts": [
    "Which running shoes work best for flat feet?"
  ],
  "trackedBrands": [
    "Brooks | brooksrunning.com"
  ],
  "maxItems": 25,
  "retries": 0
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.6:

| Field | Label |
|---|---|
| `prompt` | Prompt |
| `locale` | Locale |
| `status` | Status |
| `answerWordCount` | Answer Word Count |
| `citedDomains` | Cited Domains |
| `sourceCount` | Source Count |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/meta-ai-answer-source-and-brand-share-of-voice-tracker.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
