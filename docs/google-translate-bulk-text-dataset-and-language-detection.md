# Google Translate Bulk: Text, Dataset & Language Detection: free n8n workflow

A free n8n workflow that runs the [Google Translate Bulk: Text, Dataset & Language Detection](https://apify.com/xyrelith-data/google-translate-bulk) Apify Actor and returns `sourceText`, `sourceLanguage`, `targetLanguage`, `translatedText`, `detectionConfidence` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google translate bulk
- Platform: Google
- Workflow file: [workflows/google-translate-bulk-text-dataset-and-language-detection.json](../workflows/google-translate-bulk-text-dataset-and-language-detection.json) (import link: `https://scraperfinder.com/n8n/google-translate-bulk-text-dataset-and-language-detection.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-translate-bulk-text-dataset-and-language-detection/
- Actor: https://apify.com/xyrelith-data/google-translate-bulk
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-translate-bulk-text-dataset-and-language-detection/

## Watch the Short

- [Translate public drug research in batches](https://www.youtube.com/shorts/butstUaTw4I)

## What it does

Translate text lists or fields in any Apify dataset into up to 249 languages, with automatic language detection, confidence, alternatives, transliteration and HTML/Markdown preservation. No API key required.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | translateTexts | Pick what the actor should do. Translate text lists, translate fields in an existing Apify dataset, or detect languages only. Each mode reads its own input block below. |
| `texts` | array | no | ["Hello world"] | One string per item. Each text is translated into every selected target language. The default prefill translates one short text into German. |
| `textsText` | string | no |  | Optional textarea alternative to `texts`. Each non-empty line is treated as one text and appended after the `texts` array. |
| `datasetIds` | array | no | [] | Pick one or more Apify datasets. The actor needs access to the selected datasets, which can come from other actor runs or any dataset you can access. |
| `sourceFields` | array | no | [] | Field names to translate, e.g. `title`, `text`, `author.bio` or `comments.0`. Dot paths and list indexes are supported. Only string values are translated; other values are skipped. |
| `idField` | string | no |  | Optional field name whose value is copied to `itemId` on each output row, so you can join translations back to your own records. Empty uses the item index. |
| `outputMode` | string | no | newRows | `newRows` returns one row per dataset item, field and target language. `enrichOriginal` returns the original row with `translations` and `detectedLanguages` added, keeping every… |
| `includeSourceItem` | boolean | no | false | When on and outputMode=newRows, each output row carries `sourceItem` with the full original dataset item for easy joins. |
| `targetLanguages` | array | no | ["de"] | One or more languages to translate into. All 249 languages exposed by Google Translate are listed; the prefill uses German. |
| `sourceLanguage` | string | no | auto | `auto` detects each text separately. Set a language when you know it, especially for very short texts where detection can be ambiguous. |
| `translationEngine` | string | no | auto | `auto` uses the detailed Google endpoint for small jobs (confidence, alternatives, transliteration) and a batched endpoint for large jobs. `detailed` forces the detailed path. |
| `detailedPairLimit` | integer | no | 400 | In auto mode, the maximum number of text × target pairs that use the detailed endpoint. Larger jobs use batched translations; set engine=detailed to force details for every pair. |

10 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.10:

| Field | Label |
|---|---|
| `sourceText` | Source Text |
| `sourceLanguage` | Source Language |
| `targetLanguage` | Target Language |
| `translatedText` | Translated Text |
| `detectionConfidence` | Detection Confidence |

The full dataset has 11 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-translate-bulk-text-dataset-and-language-detection.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
