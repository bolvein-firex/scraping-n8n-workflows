# X Community Notes Dataset Explorer: free n8n workflow

A free n8n workflow that runs the [X Community Notes Dataset Explorer](https://apify.com/xyrelith-data/twitter-community-notes) Apify Actor and returns `classification`, `currentStatus`, `createdAt`, `citedUrlCount`, `ratingCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: X community notes dataset explorer
- Platform: X
- Workflow file: [workflows/x-community-notes-dataset-explorer.json](../workflows/x-community-notes-dataset-explorer.json) (import link: `https://scraperfinder.com/n8n/x-community-notes-dataset-explorer.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/x-community-notes-dataset-explorer/
- Actor: https://apify.com/xyrelith-data/twitter-community-notes
- Agent skill for the same Actor: https://scraperfinder.com/skills/x-community-notes-dataset-explorer/

## What it does

Explore X's official public Community Notes snapshots without a login: look up notes by note, post or contributor, search note text, export note ratings and aggregates, and read live post text plus status, cited sources, reason flags and contributor enrollment rows.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | latestNotes | What to look up in X's public Community Notes snapshot. Every mode reads the official cumulative snapshot files; none needs a login. |
| `noteIds` | array | no |  | Numeric note IDs to look up (mode = noteLookup) or note IDs whose individual rating rows to export (mode = ratingsLookup). Also accepts x.com/i/birdwatch/n/ links. |
| `postIds` | array | no |  | Post IDs or x.com / twitter.com status URLs to look up (mode = postLookup). Returns every note attached to each post, newest first within the post. |
| `contributorIds` | array | no |  | Pseudonymous Community Notes participant IDs (mode = contributorLookup). Returns the enrollment row and the contributor's notes. X does not publish contributor handles. |
| `keyword` | string | no |  | Case-insensitive text to find in note summaries (mode = keywordSearch). It also filters noteLookup, postLookup and contributorLookup results when set. |
| `classification` | string | no | all | Keep misleading notes, not-misleading notes, or both. |
| `currentStatus` | array | no |  | Keep notes whose current status is one of these values. Multi-select; empty means any status. Needs Include status turned on. |
| `dateFrom` | string | no |  | Only notes created on or after this date (YYYY-MM-DD, UTC). |
| `dateTo` | string | no |  | Only notes created on or before this date (YYYY-MM-DD, inclusive, UTC). |
| `misleadingReasons` | array | no |  | Keep notes with at least one selected misleading reason flag. Empty means no filter. 2026 collaborative notes carry no reason flags. |
| `notMisleadingReasons` | array | no |  | Keep notes with at least one selected not-misleading reason flag. Empty means no filter. |
| `mediaNotesOnly` | boolean | no | false | Keep only notes attached to an image or video instead of post text. |

11 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "noteLookup",
  "noteIds": [
    "2117433658881794049",
    "2019355301393134027",
    "2019781209187029053"
  ],
  "includeStatus": false,
  "searchScope": "recent",
  "maxItems": 25,
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.5:

| Field | Label |
|---|---|
| `noteId` | Note Id |
| `postId` | Post Id |
| `classification` | Classification |
| `currentStatus` | Current Status |
| `createdAt` | Created At |
| `citedUrlCount` | Cited Url Count |
| `summary` | Summary |
| `ratingCount` | Rating Count |
| `postAuthorHandle` | Post Author Handle |

The full dataset has 24 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `postId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/x-community-notes-dataset-explorer.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
