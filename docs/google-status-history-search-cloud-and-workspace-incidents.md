# Google Status History: Search, Cloud & Workspace Incidents: free n8n workflow

A free n8n workflow that runs the [Google Status History: Search, Cloud & Workspace Incidents](https://apify.com/crawlyth-forge/google-status-updates-history) Apify Actor and returns `source`, `title`, `begin`, `durationText`, `statusImpact` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google status history
- Platform: Google Search
- Workflow file: [workflows/google-status-history-search-cloud-and-workspace-incidents.json](../workflows/google-status-history-search-cloud-and-workspace-incidents.json) (import link: `https://scraperfinder.com/n8n/google-status-history-search-cloud-and-workspace-incidents.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-status-history-search-cloud-and-workspace-incidents/
- Actor: https://apify.com/crawlyth-forge/google-status-updates-history
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-status-history-search-cloud-and-workspace-incidents/

## Watch the Short

- [Match your traffic dip to status incidents](https://www.youtube.com/shorts/GrX-Qwv53Tk)

## What it does

Collect Google Search ranking updates, Google Cloud incidents, Google Workspace outages and Security Products or Looker incidents in one schema, with start and end times, duration, severity, affected products and locations, and every status update.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `sources` | array | no | ["search","cloud","workspace"] | Pick one or more official Google dashboards. Search covers ranking, crawling, indexing and serving; Cloud covers GCP products and regions; Workspace covers Gmail, Drive, Meet and… |
| `mode` | string | no | history | History returns incidents in the date range, reading each product's history page for older entries. |
| `dateFrom` | string | no |  | Start of the incident range in YYYY-MM-DD or an ISO timestamp. Leave empty to use the last 90 days in history mode, or no lower bound in monitoring mode. |
| `dateTo` | string | no |  | End of the incident range in YYYY-MM-DD or an ISO timestamp. Leave empty to include everything up to now. |
| `products` | array | no | [] | Optional product, service or app names such as Gmail, Google Compute Engine, Cloud Run or Ranking. Matching is case-insensitive and partial. |
| `incidentTypes` | array | no | ["ranking-update","service-incident"] | Ranking updates are the Search algorithm announcements (core, spam, reviews, Discover and similar). |
| `rankingUpdateTypes` | array | no | [] | Optional filter for Search ranking updates only. Selecting a kind returns only ranking updates of that kind; leave empty for all ranking updates and service incidents. |
| `severities` | array | no | [] | Optional severity filter. Severity comes from Google's severity value or the worst status icon in the incident timeline: information=low, disruption=medium, outage=high. |
| `onlyOngoing` | boolean | no | false | Return only incidents that have started and have no end time yet. |
| `maxItems` | integer | no | 100 | Stop after this many incidents. History mode fetches one detail page per returned incident beyond the live feed. |
| `sort` | string | no | newest | Newest first is best for updates and monitoring; oldest first is best for full timelines and research. |
| `monitoringStateKey` | string | no |  | Optional name for this monitor. Leave empty to derive a key from the filters, so separate schedules keep separate state. |

Starter input (edit it in **Configure input**):

```json
{
  "sources": [
    "search"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.5:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Title |
| `begin` | Begin |
| `durationText` | Duration Text |
| `incidentType` | Incident Type |
| `statusImpact` | Status Impact |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-status-history-search-cloud-and-workspace-incidents.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
