# Google Fonts & DaFont Typeface Library Explorer: free n8n workflow

A free n8n workflow that runs the [Google Fonts & DaFont Typeface Library Explorer](https://apify.com/nimbryxo-studio/google-fonts-library-metadata-extractor) Apify Actor and returns `source`, `family`, `category`, `isVariable`, `weights` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google fonts
- Platform: Google
- Workflow file: [workflows/google-fonts-library-metadata-extractor.json](../workflows/google-fonts-library-metadata-extractor.json) (import link: `https://scraperfinder.com/n8n/google-fonts-library-metadata-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-fonts-library-metadata-extractor/
- Actor: https://apify.com/nimbryxo-studio/google-fonts-library-metadata-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-fonts-library-metadata-extractor/

## Watch the Short

- [Build a font shortlist without copying pages](https://www.youtube.com/shorts/tM3zUR3niAc)

## What it does

Search and export Google Fonts metadata — categories, weights, variable axes, subsets, designers, popularity and icons — plus DaFont, Fontsource, Fontshare and 1001 Fonts by keyword, theme, category or author, with licenses, download stats, CSS/woff2/TTF files and detail-page fields.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | byFamily | What to fetch from Google Fonts. `icons` fetches the separate Material icon metadata document once and emits icon records; it does not return font-family records. |
| `families` | array | no | ["Roboto"] | Font family names, e.g. `Roboto`, `Open Sans`, `Lora`, `Playfair Display`. Case-insensitive; `displayName` aliases and duplicates are handled. Defaults to `Roboto` when empty. |
| `category` | string | no | Sans Serif | Filter the library to a single font category. Defaults to `Sans Serif` when empty. An unknown category emits a typed `invalid_category` error record. |
| `maxItems` | integer | no | 5000 | Hard cap on records emitted per run (1-5000). Defaults to 5000 so the whole font catalog (~1,959 families) fits without truncation. |
| `search` | string | no |  | Free-text search over family, display name, category, classifications, subsets, designers, and primary script/language. |
| `subsets` | array | no | [] | Only keep families that include every listed subset, e.g. `latin`, `cyrillic`, `greek`, `vietnamese`. The synthetic `menu` subset is present on every family. |
| `designers` | array | no | [] | Only keep families whose designer/foundry list contains every listed value (case-insensitive substring match). |
| `variableOnly` | boolean | no | false | Keep only families that ship a variable font with one or more axes. |
| `colorOnly` | boolean | no | false | Keep only families with color font capabilities (COLRV0/COLRV1/OTSVG). |
| `brandOnly` | boolean | no | false | Keep only families where the upstream `isBrandFont` flag is true. In the current catalog this flag equals `isNoto`; it is not a generic brand filter. |
| `notoOnly` | boolean | no | false | Keep only families in the Noto collection. |
| `sortBy` | string | no | default | Order the matched families. `popularity` and `trending` are sparse upstream snapshot ranks where lower is better (not dense 1..N positions); `dateAdded` and `lastModified` put… |

3 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "maxFilesPerFamily": 10,
  "mode": "byFamily",
  "search": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `family` | Family |
| `category` | Category |
| `isVariable` | Is Variable |
| `weights` | Weights |
| `subsets` | Subsets |
| `designers` | Designers |
| `popularity` | Popularity |
| `trending` | Trending |
| `dateAdded` | Date Added |
| `license` | License |
| `googleFontsUrl` | Google Fonts Url |
| `css2UrlFull` | Css2 Url Full |
| `fileCount` | File Count |

The full dataset has 13 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-fonts-library-metadata-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
