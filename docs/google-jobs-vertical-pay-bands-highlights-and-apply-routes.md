# Google Jobs Vertical: Pay Bands, Highlights & Apply Routes: free n8n workflow

A free n8n workflow that runs the [Google Jobs Vertical: Pay Bands, Highlights & Apply Routes](https://apify.com/xyrelith-data/google-jobs-scraper) Apify Actor and returns `title`, `employerName`, `salary`, `salaryMin`, `salaryMax` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google jobs vertical
- Platform: Google
- Workflow file: [workflows/google-jobs-vertical-pay-bands-highlights-and-apply-routes.json](../workflows/google-jobs-vertical-pay-bands-highlights-and-apply-routes.json) (import link: `https://scraperfinder.com/n8n/google-jobs-vertical-pay-bands-highlights-and-apply-routes.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-jobs-vertical-pay-bands-highlights-and-apply-routes/
- Actor: https://apify.com/xyrelith-data/google-jobs-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-jobs-vertical-pay-bands-highlights-and-apply-routes/

## What it does

Search Google's Jobs vertical by keyword, place, country and language. Export parsed salary bands, employer logos, remote and no-degree flags, Google's qualification/responsibility/benefit highlights, and every apply option with its real URL.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | Search Google Jobs, or parse Google Jobs search/share URLs you already have. |
| `searchQueries` | array | no |  | Job titles, skills or phrases. Each query is searched in every location. Example: software engineer, registered nurse, data analyst. |
| `locations` | array | no |  | Cities, regions or countries added to each search as 'jobs near ...'. Leave empty to search the whole country selected below. |
| `gl` | string | no | us | Country market for the search (Google's gl parameter). Also steers the proxy exit country. Google Jobs is not available in every market. |
| `hl` | string | no | auto | Language Google uses for the interface and for Google's own filter labels (hl parameter). Keep 'Same as country' for non-English markets: forcing English there often returns no… |
| `radiusKm` | integer | no | 0 | Best-effort radius hint appended to the search phrase. Google Jobs has no true radius parameter, so treat it as a hint, not a hard boundary. 0 disables it. |
| `datePosted` | string | no | any | Keep jobs posted in this window. Google renders the age on each card; the actor also checks the computed date before keeping a row. |
| `jobType` | string | no | any | Keep only full-time, part-time, contractor, internship or temporary roles. Rows whose employment type is unknown pass through. |
| `remoteOnly` | boolean | no | false | Keep jobs Google tags as remote or work from home, or whose location is Anywhere/Remote. |
| `noDegreeOnly` | boolean | no | false | Keep jobs where Google's 'No degree mentioned' tag is present, or whose description names no degree requirement. |
| `company` | string | no |  | Optional employer name. Added to the search and checked against each row's employer. |
| `maxItems` | integer | no | 50 | Maximum rows to save across all queries, locations and filter slices. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "software engineer"
  ],
  "locations": [
    "Austin, TX"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `jobId` | Job ID |
| `title` | Title |
| `employerName` | Employer |
| `location` | Location |
| `salary` | Salary as shown |
| `salaryMin` | Min |
| `salaryMax` | Max |
| `salaryPeriod` | Period |
| `postedAt` | Posted (approx.) |
| `source` | Via |
| `remote` | Remote |
| `applyUrl` | Apply URL |

The full dataset has 5 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-jobs-vertical-pay-bands-highlights-and-apply-routes.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
