# Coursera Courses and Specializations Lookup: free n8n workflow

A free n8n workflow that runs the [Coursera Courses and Specializations Lookup](https://apify.com/xyrelith-data/coursera-courses-and-specializations-lookup) Apify Actor and returns `title`, `slug`, `level`, `courseUrl` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Coursera courses
- Platform: Coursera
- Workflow file: [workflows/coursera-courses-and-specializations-lookup.json](../workflows/coursera-courses-and-specializations-lookup.json) (import link: `https://scraperfinder.com/n8n/coursera-courses-and-specializations-lookup.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/coursera-courses-and-specializations-lookup/
- Actor: https://apify.com/xyrelith-data/coursera-courses-and-specializations-lookup
- Agent skill for the same Actor: https://scraperfinder.com/skills/coursera-courses-and-specializations-lookup/

## What it does

Browse Coursera's public catalog of individual courses or specializations and get each one's title, slug, description, workload, difficulty level, course type and direct Coursera URL.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | courses | Select what data to fetch from Coursera. |
| `searchQuery` | string | no |  | Optional keyword to filter results by title or description (client-side). |
| `maxItems` | integer | no | 20 | Maximum number of courses to return. |

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "machine learning",
  "mode": "courses"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.1:

| Field | Label |
|---|---|
| `courseId` | Course Id |
| `title` | Title |
| `slug` | Slug |
| `level` | Level |
| `courseType` | Course Type |
| `courseUrl` | Course Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/coursera-courses-and-specializations-lookup.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
