# Clinical Trial Registry Search: US, EU, WHO, ISRCTN & EudraCT: free n8n workflow

A free n8n workflow that runs the [Clinical Trial Registry Search: US, EU, WHO, ISRCTN & EudraCT](https://apify.com/crawlyth-forge/clinicaltrials-gov-trial-registry-and-eligibility) Apify Actor and returns `source`, `briefTitle`, `overallStatus`, `phases`, `conditions` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Clinical trial registry search
- Platform: Clinical
- Workflow file: [workflows/clinical-trial-registry-search-us-eu-who-isrctn-and-eudract.json](../workflows/clinical-trial-registry-search-us-eu-who-isrctn-and-eudract.json) (import link: `https://scraperfinder.com/n8n/clinical-trial-registry-search-us-eu-who-isrctn-and-eudract.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/clinical-trial-registry-search-us-eu-who-isrctn-and-eudract/
- Actor: https://apify.com/crawlyth-forge/clinicaltrials-gov-trial-registry-and-eligibility
- Agent skill for the same Actor: https://scraperfinder.com/skills/clinical-trial-registry-search-us-eu-who-isrctn-and-eudract/

## What it does

Search clinical trials across ClinicalTrials.gov, the EU CTIS register, the WHO ICTRP portal, ISRCTN and the EU Clinical Trials Register (EudraCT). Get eligibility, status, phase, sponsors, sites, conditions, interventions, outcomes and results.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Lookup axis or mode. Search/browse modes work across registries (source-specific query fields apply); byNctIds is ClinicalTrials.gov exact lookup, byTrialId/byTrialIds look up… |
| `source` | string | no |  | Which clinical-trial registry to query. `auto` (the default when omitted) reads the host of `startUrl`, legacy source keys or trial ID shape; with no hint it uses… |
| `searchQuery` | string | no |  | Free-text query sent to the selected registry (ClinicalTrials.gov full-record search, EU CTIS title, WHO ICTRP condition/title, ISRCTN full-record query, EU CTR protocol query). |
| `conditionQuery` | string | no |  | Disease, condition or medical term across registries (e.g. `diabetes`, `breast cancer`, `Alzheimer disease`). |
| `interventionQuery` | string | no |  | Drug name, device, biological or therapy across registries (e.g. `metformin`, `pembrolizumab`, `CAR-T`). |
| `interventionTypes` | array | no | [] | ClinicalTrials.gov: keep studies with any of the selected intervention types. Empty = no filter. |
| `locationQuery` | string | no |  | ClinicalTrials.gov: geographic location text (`Boston`, `California`, `United States`). On other registries it is used as a country/location hint when `country` and `countryText`… |
| `sponsorQuery` | string | no |  | Lead sponsor or collaborator name. ClinicalTrials.gov uses `sponsorScope` to choose lead-only or lead+collaborator; other registries match sponsor organisation names. |
| `sponsorScope` | string | no |  | ClinicalTrials.gov only: match `sponsorQuery` against the lead sponsor only or against lead sponsor plus collaborators. |
| `titleQuery` | string | no |  | Words from the brief/public title, official/scientific title or acronym. |
| `outcomeQuery` | string | no |  | Words from a primary or secondary outcome measure (ClinicalTrials.gov and ISRCTN). |
| `studyIdQuery` | string | no |  | The sponsor's own study identifier on ClinicalTrials.gov (e.g. `20-0006`, `SC2900`). Exact identifier only. |

57 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "source": "auto",
  "searchQuery": "cancer immunotherapy",
  "sponsorScope": "lead",
  "ageRangeUnit": "years",
  "sort": "relevance",
  "maxItems": 25,
  "mode": "search",
  "locationQuery": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `source` | Source |
| `nctId` | Nct Id |
| `briefTitle` | Brief Title |
| `overallStatus` | Overall Status |
| `studyType` | Study Type |
| `phases` | Phases |
| `conditions` | Conditions |
| `leadSponsor` | Lead Sponsor |
| `enrollmentCount` | Enrollment Count |
| `startDate` | Start Date |
| `completionDate` | Completion Date |
| `hasResults` | Has Results |
| `studyUrl` | Study Url |

The full dataset has 16 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/clinical-trial-registry-search-us-eu-who-isrctn-and-eudract.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
