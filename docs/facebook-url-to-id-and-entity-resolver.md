# Facebook URL to ID & Entity Resolver: free n8n workflow

A free n8n workflow that runs the [Facebook URL to ID & Entity Resolver](https://apify.com/xyrelith-data/fb-url-id-resolver) Apify Actor and returns `name`, `username`, `canonicalUrl`, `status` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Facebook URL to ID
- Platform: Facebook
- Workflow file: [workflows/facebook-url-to-id-and-entity-resolver.json](../workflows/facebook-url-to-id-and-entity-resolver.json) (import link: `https://scraperfinder.com/n8n/facebook-url-to-id-and-entity-resolver.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/facebook-url-to-id-and-entity-resolver/
- Actor: https://apify.com/xyrelith-data/fb-url-id-resolver
- Agent skill for the same Actor: https://scraperfinder.com/skills/facebook-url-to-id-and-entity-resolver/

## What it does

Resolve public Facebook URLs to numeric IDs and entity details without login: Pages, profiles, groups, posts, videos, reels, photos and Ad Library ads. Returns canonical links, owner IDs, names, usernames, member counts and audit statuses.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `urls` | array | no | [] | One public Facebook link per line. Pages, profiles, groups, group posts, Page posts and permalinks, videos, watch links, Reels, photos, events, Ad Library links, fb.watch and… |
| `ids` | array | no | [] | Optional numeric Facebook IDs (Page, profile, group, post, video, Reel or photo). Each ID is resolved to its canonical URL and entity type, so a list of IDs can be audited or… |
| `includeMetadata` | boolean | no | true | Add Page category, followers and talking-about counts; group privacy, exact member count, activity, creation date, description, rules count, locations and tags; post text and… |
| `maxItems` | integer | no | 100 | Hard cap on returned records. One record is emitted for every unique input, and duplicate inputs resolving to the same entity are collapsed. |

Starter input (edit it in **Configure input**):

```json
{
  "urls": [
    "https://www.facebook.com/nintendo"
  ],
  "includeMetadata": false,
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.7:

| Field | Label |
|---|---|
| `entityType` | Type |
| `name` | Name |
| `numericId` | ID |
| `username` | Username |
| `canonicalUrl` | Canonical URL |
| `status` | Status |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/facebook-url-to-id-and-entity-resolver.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
