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
| `mode` | string | yes | searchCards | search finds cards/coins/notes by keyword; population reads a set, series or category report; lookup resolves exact IDs; listCategories, listSubcategories and listSeries show the… |
| `source` | string | no | auto | Which population report to read: PSA cards (default when no source or URL decides), NGC coins, CGC Cards (trading/sports/non-sports), CGC Comics (comics/magazines/pulps/concert… |
| `query` | string | no | 1952 Topps Mickey Mantle | Player, card, coin, comic, note, set or series keyword, for example "1952 Topps Mickey Mantle", "Morgan Dollar", "Charizard" or "morgan". |
| `setUrls` | array | no | [] | Pasted population-report page URLs. Supported hosts: psacard.com/pop, ngccoin.com/population-report, cgccards.com/population-report, cgccomics.com/population-report and… |
| `headingIds` | array | no | [] | Numeric PSA set heading IDs (last path segment of a PSA pop URL). For NGC/CGC, numeric series/group IDs are also accepted here when seriesId is empty. |
| `seriesId` | integer | no |  | NGC research group ID or CGC research group/set ID (population/listSeries). Use listSeries to discover IDs. |
| `categoryId` | integer | no |  | NGC coin category ID, CGC card category ID, or PMG note category ID (with countryId). Use listCategories/listSubcategories to discover IDs. |
| `subcategoryId` | integer | no |  | NGC subcategory ID, CGC set-family subcategory ID, or PMG denomination subcategory ID. |
| `countryId` | integer | no |  | PMG country ID from listCategories; use it to list that country's note categories or, together with categoryId, its denominations. |
| `populationIds` | array | no | [] | Exact NGC population IDs, CGC population IDs or PMG note IDs for mode=lookup. The legacy populationId key is accepted in code. |
| `specNumbers` | array | no | [] | PSA spec IDs to pick out of the supplied set (mode=cardPopulation or lookup). Also accepts comma-separated values. |
| `vertical` | string | no | auto | CGC Cards vertical (trading-cards, sports-cards, non-sports-cards) or CGC Comics vertical (comics, magazines, pulps, concert-posters, lobby-cards). |

19 more optional fields on the Actor's Input tab.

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
