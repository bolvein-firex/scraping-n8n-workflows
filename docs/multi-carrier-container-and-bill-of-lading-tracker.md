# Container, Vessel & Freight Tracker: Maersk, MSC & More: free n8n workflow

A free n8n workflow that runs the [Container, Vessel & Freight Tracker: Maersk, MSC & More](https://apify.com/crawlyth-forge/multi-carrier-container-tracking) Apify Actor and returns `source`, `carrier`, `trackingNumber`, `containerNumber`, `vesselName` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Container, vessel
- Platform: Container,
- Workflow file: [workflows/multi-carrier-container-and-bill-of-lading-tracker.json](../workflows/multi-carrier-container-and-bill-of-lading-tracker.json) (import link: `https://scraperfinder.com/n8n/multi-carrier-container-and-bill-of-lading-tracker.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/multi-carrier-container-and-bill-of-lading-tracker/
- Actor: https://apify.com/crawlyth-forge/multi-carrier-container-tracking
- Agent skill for the same Actor: https://scraperfinder.com/skills/multi-carrier-container-and-bill-of-lading-tracker/

## What it does

Track ocean containers and bills of lading across MSC, Maersk, ONE, Evergreen, COSCO and ZIM, look up ships by name, IMO, MMSI or port on VesselFinder and MyShipTracking, and read live Freightos Baltic Index container rates.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `trackingNumbers` | array | yes | [] | Container numbers (11 characters, e.g. `MEDU1234562`), master bill-of-lading numbers (e.g. `MEDUUG990010`, `261048375`, `NB6BS4513400`, `149611057930`) or booking references. |
| `carrier` | string | no | auto | Leave on Auto-detect to resolve the line from the number. Force a carrier when a leased container or an ambiguous reference needs it. |
| `referenceType` | string | no | auto | How to read each number. Auto-detect handles 11-character container numbers, carrier prefixes and standard bill-of-lading formats. |
| `includeEvents` | boolean | no | true | Add every movement the carrier reports to each record. Turn off for a compact status-only dataset. |
| `maxEvents` | integer | no | 0 | Keep only the latest N movements per container. 0 keeps every movement the carrier reports. |
| `onlyChanged` | boolean | no | false | Scheduling mode: store a snapshot in the actor's named key-value store and emit only containers whose status, latest movement, event count, estimated arrival or actual arrival… |
| `maxItems` | integer | no | 100 | Hard cap on emitted container records. A bill of lading with several containers emits one record per container. |

Starter input (edit it in **Configure input**):

```json
{
  "trackingNumbers": [
    "MEDU1234562"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.8:

| Field | Label |
|---|---|
| `source` | Source |
| `carrier` | Carrier |
| `trackingNumber` | Tracking Number |
| `containerNumber` | Container Number |
| `vesselName` | Vessel Name |
| `indexCode` | Index Code |
| `status` | Status |
| `portOfLoading` | Port Of Loading |
| `portOfDischarge` | Port Of Discharge |
| `estimatedArrival` | Estimated Arrival |
| `actualArrival` | Actual Arrival |
| `delayDays` | Delay Days |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/multi-carrier-container-and-bill-of-lading-tracker.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
