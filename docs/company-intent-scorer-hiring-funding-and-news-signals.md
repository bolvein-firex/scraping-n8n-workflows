# Company Intent Scorer: Hiring, Funding & News Signals: free n8n workflow

A free n8n workflow that runs the [Company Intent Scorer: Hiring, Funding & News Signals](https://apify.com/dataspryva/company-intent-scorer-hiring-funding-and-news) Apify Actor and returns `companyName`, `domain`, `grade`, `score`, `priorityFlag` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Company intent scorer
- Platform: Company
- Workflow file: [workflows/company-intent-scorer-hiring-funding-and-news-signals.json](../workflows/company-intent-scorer-hiring-funding-and-news-signals.json) (import link: `https://scraperfinder.com/n8n/company-intent-scorer-hiring-funding-and-news-signals.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/company-intent-scorer-hiring-funding-and-news-signals/
- Actor: https://apify.com/dataspryva/company-intent-scorer-hiring-funding-and-news
- Agent skill for the same Actor: https://scraperfinder.com/skills/company-intent-scorer-hiring-funding-and-news-signals/

## Watch the Short

- [Find which companies are worth a recruiting call](https://www.youtube.com/shorts/ToA7X4D2VeM)

## What it does

Grade a list of companies A-D on real buying-readiness signals - hiring activity, funding events, and news momentum - with a plain-English reason behind every score for sales prioritization.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | score | Score every company, or compare this run with the previous run for the same monitor key. |
| `companiesText` | string | no |  | Paste company names, one per line. Domains and careers URLs are accepted in the advanced list below. |
| `companies` | array | no |  | Advanced list. Each item can include companyName (or name), domain, careersUrl, ats, atsToken and disambiguator. Plain strings are also accepted. |
| `signals` | array | no | ["hiring","funding","news","execChanges","layoffs","techStack"] | Buying signals to check. Disabling a scored signal normalizes the remaining weights to 100. |
| `lookbackDays` | integer | no | 90 | Funding, news and executive-change window. News trend counts also cover 7, 30 and 90 days. |
| `minScore` | integer | no | 0 | Drop scored companies below this intent score. Error records are always kept. |
| `targetTechnology` | string | no |  | Optional technology to check on the company homepage, e.g. HubSpot or Marketo. The gap result does not change the intent score. |
| `includeRawSignals` | boolean | no | false | In full output, add sample job titles and the top news headlines for auditing. |
| `outputFormat` | string | no | compact | compact returns ranking fields plus top signals. full adds the score breakdown and per-signal detail. |
| `maxCompanies` | integer | no | 100 | Hard cap on companies processed per run. |
| `maxConcurrency` | integer | no | 3 | How many companies to process in parallel. Lower values are gentler on public sources. |
| `monitorKey` | string | no |  | (mode=monitor) Name of the tracking history. Use the same key each run to compare against the previous snapshot. |

1 more optional field on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "companiesText": "Figma\nNotion\nLinear",
  "maxCompanies": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxCompanies` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `companyName` | Company |
| `domain` | Domain |
| `grade` | Grade |
| `score` | Score |
| `priorityFlag` | Priority |
| `topSignal` | Top Signal |
| `rationale` | Rationale |

The full dataset has 10 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/company-intent-scorer-hiring-funding-and-news-signals.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
