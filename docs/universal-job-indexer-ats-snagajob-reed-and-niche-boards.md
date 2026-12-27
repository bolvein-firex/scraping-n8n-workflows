# Universal Job Indexer: ATS, Snagajob, Reed & Niche Boards: free n8n workflow

A free n8n workflow that runs the [Universal Job Indexer: ATS, Snagajob, Reed & Niche Boards](https://apify.com/dataspryva/universal-job-indexer) Apify Actor and returns `source`, `title`, `company`, `platform`, `locations` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Universal job indexer
- Platform: Universal
- Workflow file: [workflows/universal-job-indexer-ats-snagajob-reed-and-niche-boards.json](../workflows/universal-job-indexer-ats-snagajob-reed-and-niche-boards.json) (import link: `https://scraperfinder.com/n8n/universal-job-indexer-ats-snagajob-reed-and-niche-boards.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/universal-job-indexer-ats-snagajob-reed-and-niche-boards/
- Actor: https://apify.com/dataspryva/universal-job-indexer
- Agent skill for the same Actor: https://scraperfinder.com/skills/universal-job-indexer-ats-snagajob-reed-and-niche-boards/

## What it does

Collect job postings from 78+ ATS platforms and job boards, plus Snagajob hourly jobs, Reed, RemoteOK and Arbeitnow, CDL trucking, aviation, physician and travel-nursing boards, with pay, location, job type and change tracking.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | platforms | How the sources are supplied. The original four ATS modes stay first; source-specific modes pick the matching workflow when `source` is set. |
| `source` | string | no | auto | Which source group to read. `ats` keeps the original 78-platform ATS / job-board index; other values pick an incorporated board or feed. `auto` detects the source from pasted URLs. |
| `platforms` | array | no | [] | Entries like `greenhouse:stripe`, `lever:spotify`, `ashby:ramp`, `workday:salesforce/External_Career_Site`, `niceboard:unitedwayjobbank`, or `wp-job-manager:https://example.com`. |
| `urls` | array | no | [] | Paste any public careers page, ATS board URL or individual job URL. The platform is auto-detected. |
| `companies` | array | no | [] | Company names or website domains. The actor looks for the careers page and ATS, then falls back to known ATS board patterns. |
| `jobBoardUrls` | array | no | [] | Public job-board URLs. Niceboard and WP Job Manager get native feeds; other boards are read through JobPosting JSON-LD or embedded JSON. |
| `jobIds` | array | no | [] | Job IDs or result URLs for byId / jobDetails modes (PracticeLink, Vivian Health, expanded feeds). URLs and bare IDs are both accepted. |
| `slugs` | array | no | [] | Used with `platform` in bySlugs mode: Personio/BambooHR/Rippling/Jobvite slug, ADP cid or `cid\|ccId\|lang`, Paylocity company GUID, or UKG `tenant/board-id`. Board URLs also work. |
| `platform` | string | no | personio | The HR/payroll platform used for every entry in `slugs` (mode=bySlugs). |
| `indexName` | string | no | default | Persistent index name. Reuse it on scheduled runs to keep firstSeenAt / changed / closed history in the named key-value store and dataset. |
| `indexView` | string | no | all | All current open jobs, only jobs new in this run, only changed jobs, or only jobs closed in this run. |
| `keyword` | string | no |  | Case-insensitive text match in the title, or in the title and description. |

44 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "source": "ats",
  "platforms": [
    "greenhouse:airbnb"
  ],
  "includeDetails": false,
  "discipline": "nursing",
  "maxJobsPerSource": 1,
  "maxItems": 25,
  "mode": "platforms",
  "location": "New York, NY",
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Title |
| `company` | Company |
| `jobId` | Job Id |
| `platform` | Platform |
| `locations` | Locations |
| `workplaceType` | Workplace Type |
| `employmentType` | Employment Type |
| `postedAt` | Posted At |
| `status` | Status |
| `firstSeenAt` | First Seen At |
| `applyUrl` | Apply Url |

The full dataset has 3 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/universal-job-indexer-ats-snagajob-reed-and-niche-boards.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
