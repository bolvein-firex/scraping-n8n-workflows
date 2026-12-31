# TEAC & TEAR Tax Doctrine Finder: Spanish Tax Rulings & Criteria: free n8n workflow

A free n8n workflow that runs the [TEAC & TEAR Tax Doctrine Finder: Spanish Tax Rulings & Criteria](https://apify.com/xyrelith-data/teac-dyctea-doctrine-finder) Apify Actor and returns `source`, `tribunal`, `resolutionDate`, `calificacion`, `subject` and more as clean, deduped rows for Google Sheets or your next node.

- Job: TEAC & TEAR tax doctrine
- Platform: TEAC
- Workflow file: [workflows/teac-and-tear-tax-doctrine-finder-spanish-tax-rulings-and-criteria.json](../workflows/teac-and-tear-tax-doctrine-finder-spanish-tax-rulings-and-criteria.json) (import link: `https://scraperfinder.com/n8n/teac-and-tear-tax-doctrine-finder-spanish-tax-rulings-and-criteria.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/teac-and-tear-tax-doctrine-finder-spanish-tax-rulings-and-criteria/
- Actor: https://apify.com/xyrelith-data/teac-dyctea-doctrine-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/teac-and-tear-tax-doctrine-finder-spanish-tax-rulings-and-criteria/

## Watch the Short

- [Find the tax criteria behind your VAT review](https://www.youtube.com/shorts/Uyvf6JOH3mI)

## What it does

Search Spain's TEAC and TEAR economic-administrative tax doctrine in DYCTEA and the 1998-2013 historical TEAC archive. Get binding doctrine, criterion text, resolution metadata, cited norms, concept tags and optional full resolution text.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | `search` runs a free-text and filtered search. `byNumber` looks up exact resolution numbers or criterion URLs/IDs. `byTribunal` browses one or more DYCTEA tribunals. |
| `source` | string | no |  | Which database(s) to search. Leave empty to use the mode default: DYCTEA for search/byTribunal/byTaxConcept/doctrine, both databases for byNumber, and historical for historical. |
| `searchText` | string | no |  | Free text. In DYCTEA every word must appear; in the historical archive the phrase is matched as published. Leave empty to browse with filters. |
| `exactPhrase` | string | no |  | Optional phrase that must appear verbatim in DYCTEA; in the historical archive it is an additional required phrase. Combine with Search text if needed. |
| `searchIn` | string | no | criterios | Where the free text is matched: the criterion text, the full resolution text, or both. |
| `criteriaType` | string | no | all | Binding doctrine (`Doctrina`) is the TEAC doctrine that binds the tax administration. `All criteria` includes non-binding TEAR criteria. |
| `tribunals` | array | no | [] | Keep only these DYCTEA resolving units. Leave empty for all. The historical archive only contains the central TEAC; use Historical vocalía there. |
| `taxConcept` | string | no |  | Browse criteria tagged with a main Spanish tax. In DYCTEA it uses the site's own concept taxonomy; in the historical archive it maps to the corresponding level-1 area where one… |
| `concepts` | array | no | [] | DYCTEA-only concept tags such as `Exenciones`, `Operaciones vinculadas` or `Prescripción`. The site accepts at most three concept filters in total, counting Tax concept. |
| `norm` | string | no |  | DYCTEA-only filter by the norm cited in the criterion. Pass a law title (e.g. `Ley 58/2003 General Tributaria`) or the site code (e.g. `01:01:00:00:00`). |
| `precepto` | string | no |  | DYCTEA-only article/provision within Cited norm, e.g. `221` or `34.1`. Requires norm. |
| `dateFrom` | string | no |  | Earliest resolution date. Use YYYY-MM-DD or DD/MM/YYYY. |

12 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchText": "operaciones vinculadas",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.4:

| Field | Label |
|---|---|
| `source` | Source |
| `criterionId` | Criterion Id |
| `tribunal` | Tribunal |
| `resolutionDate` | Resolution Date |
| `calificacion` | Calificacion |
| `subject` | Subject |
| `documentUrl` | Document Url |

The full dataset has 4 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/teac-and-tear-tax-doctrine-finder-spanish-tax-rulings-and-criteria.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
