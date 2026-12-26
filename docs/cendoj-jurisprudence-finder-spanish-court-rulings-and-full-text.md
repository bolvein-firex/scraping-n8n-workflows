# CENDOJ Jurisprudence Finder: Spanish Court Rulings & Full Text: free n8n workflow

A free n8n workflow that runs the [CENDOJ Jurisprudence Finder: Spanish Court Rulings & Full Text](https://apify.com/xyrelith-data/cendoj-jurisprudence-finder) Apify Actor and returns `roj`, `ecli`, `court`, `resolutionDate`, `documentUrl` and more as clean, deduped rows for Google Sheets or your next node.

- Job: CENDOJ jurisprudence
- Platform: CENDOJ
- Workflow file: [workflows/cendoj-jurisprudence-finder-spanish-court-rulings-and-full-text.json](../workflows/cendoj-jurisprudence-finder-spanish-court-rulings-and-full-text.json) (import link: `https://scraperfinder.com/n8n/cendoj-jurisprudence-finder-spanish-court-rulings-and-full-text.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/cendoj-jurisprudence-finder-spanish-court-rulings-and-full-text/
- Actor: https://apify.com/xyrelith-data/cendoj-jurisprudence-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/cendoj-jurisprudence-finder-spanish-court-rulings-and-full-text/

## What it does

Search Spain's official CENDOJ case-law database by text, ROJ, ECLI, court, jurisdiction, date and more. Get structured ruling metadata, official document and PDF links, and optional full judgment text with cited legislation.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | `search` runs a CENDOJ search with any combination of query and filters. `byIdentifiers` looks up exact ROJ, ECLI, resolution numbers or pasted CENDOJ document URLs. |
| `searchQuery` | string | no |  | Free-text search (mode=search). CENDOJ syntax works: `Y` (AND), `O` (OR), `NO` (NOT), "exact phrase", and `*` wildcards (max 8). Leave empty to search by filters only. |
| `identifiers` | array | no | [] | Exact identifiers to look up (mode=byIdentifiers). Accepts ROJ (e.g. `STS 3877/2014`), ECLI (e.g. `ECLI:ES:TS:2014:3877`), a resolution number (e.g. |
| `maxItems` | integer | no | 50 | Maximum number of rulings to save. CENDOJ returns at most 200 per query; when you ask for more, the actor automatically splits date ranges and deduplicates the results. |
| `sort` | string | no | Newest first | Result order. Newest/Oldest first support collecting more than 200 results by splitting date ranges; the other orders are capped by CENDOJ at 200. |
| `jurisdictions` | array | no | [] | Keep only rulings from these jurisdictions. Leave empty for all. |
| `courtTypes` | array | no | [] | Keep only these courts and chambers. Leave empty for all. |
| `resolutionTypes` | array | no | [] | Keep only these broad decision types: Auto (interlocutory order), Sentencia (judgment) or Acuerdo (agreement). |
| `resolutionSubtypes` | array | no | [] | Narrow by specific decision subtype. Leave empty for all. |
| `section` | string | no |  | Section number as used by the court (e.g. `5`). Leave empty for all sections. |
| `sectionAuto` | string | no | any | Destination section for admission orders of cassation appeals. |
| `plenaryOnly` | boolean | no | false | Only rulings decided by the full court (Pleno) of the Tribunal Supremo or Audiencia Nacional. |

15 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "despido improcedente",
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.7:

| Field | Label |
|---|---|
| `roj` | Roj |
| `ecli` | Ecli |
| `court` | Court |
| `resolutionDate` | Resolution Date |
| `resolutionType` | Resolution Type |
| `documentUrl` | Document Url |

The full dataset has 3 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/cendoj-jurisprudence-finder-spanish-court-rulings-and-full-text.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
