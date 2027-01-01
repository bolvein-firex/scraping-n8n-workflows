# India Company Registry (MCA) Lookup & New Incorporations: free n8n workflow

A free n8n workflow that runs the [India Company Registry (MCA) Lookup & New Incorporations](https://apify.com/xyrelith-data/india-company-registry-mca-lookup) Apify Actor and returns `cin`, `llpin`, `din`, `name`, `status` and more as clean, deduped rows for Google Sheets or your next node.

- Job: India company registry
- Platform: India
- Workflow file: [workflows/india-company-registry-mca-lookup-and-new-incorporations.json](../workflows/india-company-registry-mca-lookup-and-new-incorporations.json) (import link: `https://scraperfinder.com/n8n/india-company-registry-mca-lookup-and-new-incorporations.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/india-company-registry-mca-lookup-and-new-incorporations/
- Actor: https://apify.com/xyrelith-data/india-company-registry-mca-lookup
- Agent skill for the same Actor: https://scraperfinder.com/skills/india-company-registry-mca-lookup-and-new-incorporations/

## What it does

Look up Indian companies by CIN, LLPIN or name, resolve directors by DIN, filter the MCA register by state, ROC, industry, type, status or incorporation-date window, and monitor new incorporations. No login, API key or proxy setup.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | byCIN | What to fetch. `byCIN` looks up companies/LLPs by CIN or LLPIN, `byName` resolves company names, `byDIN` resolves a director, `browse` filters the register, `newIncorporations`… |
| `cins` | array | no | [] | Corporate Identification Numbers (21 characters, e.g. `L17110MH1973PLC019786`) or LLPINs (e.g. `AAA-1206`). Used by `mode=byCIN`. |
| `names` | array | no | [] | Full or partial company names to search, e.g. `Tata Consultancy`. Used by `mode=byName`. |
| `dins` | array | no | [] | 8-digit Director Identification Numbers, e.g. `00001623`. Used by `mode=byDIN`. |
| `state` | string | no |  | Restrict browse/new-incorporation results to one state or union territory. |
| `rocCode` | string | no |  | Restrict to one ROC office. Values follow the MCA/register labels, including the post-2026 split offices. |
| `industry` | string | no |  | Broad National Industrial Classification section used by the register's directory filter. |
| `nicCode` | string | no |  | Exact or prefix NIC activity code, e.g. `62013` or `62`. Filtered against the code embedded in each CIN. |
| `companyType` | string | no |  | Legal form filter, e.g. private limited, public limited, OPC, LLP or Section 8 company. |
| `status` | string | no |  | Registration status filter. |
| `ageCategory` | string | no |  | Age band filter for browse mode. |
| `paidUpCapitalRange` | string | no |  | Paid-up capital band filter for browse mode. |

11 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "cins": [
    "L17110MH1973PLC019786"
  ],
  "includeDirectorAppointments": false,
  "maxItems": 25,
  "mode": "byCIN"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.17:

| Field | Label |
|---|---|
| `cin` | Cin |
| `llpin` | Llpin |
| `din` | Din |
| `name` | Name |
| `status` | Status |
| `rocCode` | Roc Code |
| `incorporationDate` | Incorporation Date |
| `registrationDate` | Registration Date |
| `state` | State |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/india-company-registry-mca-lookup-and-new-incorporations.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
