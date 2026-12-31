# Public Google Workspace Exporter: Sheets, Docs, Forms & Drive: free n8n workflow

A free n8n workflow that runs the [Public Google Workspace Exporter: Sheets, Docs, Forms & Drive](https://apify.com/xyrelith-data/google-workspace-public-exporter) Apify Actor and returns `title`, `name`, `sheetTitle`, `rowNumber`, `questionText` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Public google workspace exporter
- Platform: Public
- Workflow file: [workflows/public-google-workspace-exporter-sheets-docs-forms-and-drive.json](../workflows/public-google-workspace-exporter-sheets-docs-forms-and-drive.json) (import link: `https://scraperfinder.com/n8n/public-google-workspace-exporter-sheets-docs-forms-and-drive.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/public-google-workspace-exporter-sheets-docs-forms-and-drive/
- Actor: https://apify.com/xyrelith-data/google-workspace-public-exporter
- Agent skill for the same Actor: https://scraperfinder.com/skills/public-google-workspace-exporter-sheets-docs-forms-and-drive/

## What it does

Export public Google Sheets, Docs, Slides, Forms, Drive folders and Calendars without connecting a Google account. Reads typed sheet rows, document text and Markdown, slide notes, form questions, recursive folder metadata and calendar events from links shared with anyone.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `startUrls` | array | yes | ["`https://docs.google.com/spreadsheets/d/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms/edit"]` | Links shared with 'Anyone with the link'. Sheets, Docs, Slides, Forms, Drive folders and public Calendar ICS feeds can be mixed. |
| `mode` | string | no | auto | Export every detected source, or restrict the run to one Google product. |
| `sheetTabs` | array | no | [] | Leave empty to export every tab. Add tab names such as 'Orders' or numeric gids such as '0'. Only applies to Sheets URLs. |
| `sheetRange` | string | no |  | Optional cell range such as A1:F200, A1:F, or A:F applied to each selected sheet tab. |
| `detectHeaders` | boolean | no | true | When on, the chosen row becomes the field names. When off, columns are named columnA, columnB, and so on. |
| `headerRow` | integer | no | 1 | 1-based row used as the header when header detection is on. |
| `sheetQuery` | string | no |  | Optional filter such as select A,B where C > 10 order by A. Uses the public Google Visualization query language for Sheets. |
| `includeFormulas` | boolean | no | false | Add a formulas object to sheet rows with the original formula for cells that contain one. XLSX path only. |
| `includeHyperlinks` | boolean | no | false | Add a hyperlinks object to sheet rows with the link target for cells that contain one. XLSX path only. |
| `includeSlideNotes` | boolean | no | true | Add the speaker notes text to each slide record. |
| `folderMaxDepth` | integer | no | 3 | How many subfolder levels to descend. 0 lists the root folder only; 3 lists root, children, grandchildren and great-grandchildren entries. |
| `calendarFrom` | string | no |  | Optional inclusive lower bound as YYYY-MM-DD or an ISO date-time. Events that end before this bound are skipped. |

7 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "startUrls": [
    "https://docs.google.com/spreadsheets/d/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms/edit"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `title` | Title |
| `name` | Name |
| `sheetTitle` | Sheet Title |
| `rowNumber` | Row Number |
| `questionText` | Question Text |
| `start` | Start |
| `folderPathString` | Folder Path String |
| `errorType` | Error Type |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/public-google-workspace-exporter-sheets-docs-forms-and-drive.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
