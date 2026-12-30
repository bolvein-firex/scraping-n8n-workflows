# Czech Jobs.cz Postings, Salary & Brigady Finder: free n8n workflow

A free n8n workflow that runs the [Czech Jobs.cz Postings, Salary & Brigady Finder](https://apify.com/xyrelith-data/czech-jobs-cz-postings-salary-and-brigady-finder) Apify Actor and returns `title`, `company`, `location`, `salaryText`, `employmentTypes` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Czech Jobs.cz postings, salary
- Platform: Czech
- Workflow file: [workflows/czech-jobs-cz-postings-salary-and-brigady-finder.json](../workflows/czech-jobs-cz-postings-salary-and-brigady-finder.json) (import link: `https://scraperfinder.com/n8n/czech-jobs-cz-postings-salary-and-brigady-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/czech-jobs-cz-postings-salary-and-brigady-finder/
- Actor: https://apify.com/xyrelith-data/czech-jobs-cz-postings-salary-and-brigady-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/czech-jobs-cz-postings-salary-and-brigady-finder/

## What it does

Search Jobs.cz postings and brigady gigs by keyword, city or profession. Get salary (including hidden ranges), full descriptions, benefits, education, languages, contract, remote type, dates, logo, Atmoskop and contact details.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. Search by keyword, browse a city/region, browse a profession, browse the separate part-time brigady board, or scrape specific jobs.cz search and job URLs. |
| `searchQueries` | array | no | [] | One or more free-text keywords, e.g. `python`, `účetní`, `řidič`. Each query is paginated and results are de-duplicated. |
| `startUrls` | array | no | [] | jobs.cz search pages, job detail pages, brigady pages, or employer-branded job URLs. Job URLs return full detail when the page publishes it; employer pages return title, company… |
| `location` | string | no |  | Curated city/region. Required for mode=byLocation; narrows keyword and category searches; limits brigady to a 10-50 km radius. Pick `(none)` for no restriction. |
| `locationSlugCustom` | string | no |  | jobs.cz URL slug for a city not in the dropdown, e.g. `vsetin` or `havirov`. Overrides `location`. Use lowercase, no diacritics, hyphens for spaces. Not supported in mode=brigady. |
| `category` | string | no |  | Curated profession/category. Required for mode=byCategory; narrows a city browse. Pick `(none)` for no restriction. Not applied in mode=brigady. |
| `categorySlugCustom` | string | no |  | jobs.cz URL slug for a profession not in the dropdown, e.g. `architekt` or `ucitel`. Overrides `category`. Use the slug exactly as jobs.cz shows it. Not applied in mode=brigady. |
| `salaryMinCzk` | integer | no | 0 | Only return main-board jobs at or above this gross monthly salary in Czech crowns. jobs.cz filters on each ad's internal salary data, so non-disclosing ads are not excluded and… |
| `hourlyRateMin` | string | no | any | Only return brigady gigs at or above this hourly rate. jobs.cz offers exactly these five fixed thresholds. Ignored in every other mode; use `salaryMinCzk` there. |
| `radiusKm` | string | no |  | Widen or narrow the distance match around a location. Has no effect without a location. The current jobs.cz search app ignores radius, so these runs use the legacy jobs.cz pages. |
| `datePosted` | string | no | any | Restrict results to jobs posted or updated within this window. Works in every mode, including brigady. |
| `employmentTypes` | array | no | [] | Full-time, part-time, internship/trainee or temporary work. Leave empty for any. Ignored in mode=brigady. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "python"
  ],
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `title` | Title |
| `company` | Company |
| `location` | Location |
| `salaryText` | Salary Text |
| `employmentTypes` | Employment Types |
| `postedDate` | Posted Date |
| `url` | Url |

The full dataset has 7 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/czech-jobs-cz-postings-salary-and-brigady-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
