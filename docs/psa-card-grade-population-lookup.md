# PSA, NGC, CGC & PMG Graded Collectible Population Lookup: free n8n workflow

A free n8n workflow that runs the [PSA, NGC, CGC & PMG Graded Collectible Population Lookup](https://apify.com/dataspryva/psa-card-grade-population-lookup) Apify Actor and returns `subject`, `cardNumber`, `variety`, `setName`, `setYear` and more as clean, deduped rows for Google Sheets or your next node.

- Job: PSA, NGC, CGC
- Platform: PSA,
- Workflow file: [workflows/psa-card-grade-population-lookup.json](../workflows/psa-card-grade-population-lookup.json) (import link: `https://scraperfinder.com/n8n/psa-card-grade-population-lookup.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/psa-card-grade-population-lookup/
- Actor: https://apify.com/dataspryva/psa-card-grade-population-lookup
- Agent skill for the same Actor: https://scraperfinder.com/skills/psa-card-grade-population-lookup/

## Watch the Short

- [Put card grade counts in your content sheet](https://www.youtube.com/shorts/DGsjqR6TqJM)

## What it does

Look up graded collectible populations across PSA cards, NGC coins, CGC cards and comics, and PMG banknotes. Search by keyword, set or series URL, or ID for grade-by-grade counts, totals and gem rates.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchCards | Search cards by keyword, fetch a full set population report, or look up specific spec numbers. |
| `query` | string | no | 1952 Topps Mickey Mantle | Player, card, set or year to search, for example "1952 Topps Mickey Mantle" or "Charizard". |
| `setUrls` | array | no | [] | PSA population set links, for example `https://www.psacard.com/pop/baseball-cards/1952/topps/49722.` Used by setPopulation and as the set context for cardPopulation. |
| `headingIds` | array | no | [] | Numeric PSA set IDs from a population URL's last path segment. Use when you already store set IDs. |
| `specNumbers` | array | no | [] | PSA spec IDs to pick out of the supplied set (mode=cardPopulation). Also accepts comma-separated values. |
| `category` | string | no | all | Limit search results and label records with the collectible category. Choose All to search every category. |
| `subjectContains` | string | no |  | Keep only cards whose player, character or subject contains this text. |
| `varietyContains` | string | no |  | Keep only cards whose variety, parallel or pedigree contains this text. |
| `minTotal` | integer | no |  | Keep cards with at least this many graded copies. |
| `maxTotal` | integer | no |  | Keep cards with at most this many graded copies. |
| `minGrade10` | integer | no |  | Keep cards with at least this many PSA 10 copies. |
| `maxGrade10` | integer | no |  | Keep cards with at most this many PSA 10 copies. |

7 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 3,
  "mode": "searchCards",
  "maxTotal": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxTotal` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `specId` | Spec Id |
| `subject` | Subject |
| `cardNumber` | Card Number |
| `variety` | Variety |
| `setName` | Set Name |
| `setYear` | Set Year |
| `grade10Count` | Grade10 Count |
| `grade9Count` | Grade9 Count |
| `totalGraded` | Total Graded |
| `gemRate` | Gem Rate |
| `popUrl` | Pop Url |

The full dataset has 27 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/psa-card-grade-population-lookup.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
