# EURES, Jobindex & Werk.nl European Job Vacancies: free n8n workflow

A free n8n workflow that runs the [EURES, Jobindex & Werk.nl European Job Vacancies](https://apify.com/vexaloom-labs/eures-cross-border-job-search-and-vacancy-lookup) Apify Actor and returns `source`, `title`, `employerName`, `countries`, `salaryText` and more as clean, deduped rows for Google Sheets or your next node.

- Job: EURES, jobindex
- Platform: EURES,
- Workflow file: [workflows/eures-cross-border-job-search-and-vacancy-lookup.json](../workflows/eures-cross-border-job-search-and-vacancy-lookup.json) (import link: `https://scraperfinder.com/n8n/eures-cross-border-job-search-and-vacancy-lookup.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/eures-cross-border-job-search-and-vacancy-lookup/
- Actor: https://apify.com/vexaloom-labs/eures-cross-border-job-search-and-vacancy-lookup
- Agent skill for the same Actor: https://scraperfinder.com/skills/eures-cross-border-job-search-and-vacancy-lookup/

## Watch the Short

- [Cross-border vacancies, ready for your hiring sheet](https://www.youtube.com/shorts/s-50u5Ehi1A)

## What it does

Search European job vacancies on EURES across the EEA, Denmark's Jobindex and the Netherlands' Werk.nl by keyword, country, region, sector and contract type. Get salaries, working hours, benefits, deadlines, employers and contacts.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. `search` works for every source. `byIds` accepts IDs and full vacancy URLs (EURES, Werk.nl, Arbeitnow, JobTech Dev) and auto-detects the source from pasted URLs. |
| `source` | string | no |  | Which European job board to query. EURES is the EU/EEA cross-border index; Jobindex.dk covers Denmark; Werk.nl covers the Netherlands; Arbeitnow covers Germany/Europe; JobTech Dev… |
| `searchQuery` | string | no | developer | Single keyword or phrase, for example `developer` or `verpleegkundige`. Used by every source; JobTech and Jobindex use it directly, Werk.nl and Arbeitnow also accept multiple… |
| `keywords` | array | no | [] | One or more extra search terms; each term is searched and de-duplicated. Used by Werk.nl, JobTech Dev and Arbeitnow, and added to the EURES/Jobindex term list. |
| `searchIn` | string | no | EVERYWHERE | Where EURES matches `searchQuery`: everywhere, title, description or employer name. |
| `jobIds` | array | no | [] | Vacancy identifiers or full detail-page URLs. EURES IDs/URLs, Werk.nl reference numbers/URLs, Arbeitnow job URLs and JobTech Dev ad IDs/URLs are accepted; pasted URLs are… |
| `countries` | array | no | [] | Restrict job locations to these countries. EURES accepts all 31 EEA country codes; Werk.nl sends them as its work-location country facet; other sources are filtered client-side… |
| `regionCodes` | array | no | [] | EURES NUTS region codes such as `deb` (Berlin) or `no0b`; finer codes from `nutsRegionCodes` are matched to the nearest supported parent region and combine with `countries` as a… |
| `region` | array | no | [] | Jobindex.dk region, area or municipality IDs. Required for `mode=byRegion`; optional filter on other Jobindex modes. |
| `category` | array | no | [] | Jobindex.dk job category IDs. Required for `mode=byCategory`; optional filter on other Jobindex modes. |
| `companyId` | array | no | [] | Numeric Jobindex company IDs, found in `companyProfileUrl`. Required for `mode=byCompany`; optional on other Jobindex modes. |
| `location` | string | no |  | Dutch city, region or postcode, for example `Utrecht`, `Amsterdam` or `1011AB`. Leave empty for the whole Netherlands. |

38 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "source": "eures",
  "maxItems": 25,
  "maxPages": 1,
  "mode": "search",
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.1.3:

| Field | Label |
|---|---|
| `source` | Source |
| `title` | Title |
| `employerName` | Employer Name |
| `countries` | Countries |
| `locations` | Locations |
| `salaryText` | Salary Text |
| `publicationDate` | Publication Date |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/eures-cross-border-job-search-and-vacancy-lookup.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
