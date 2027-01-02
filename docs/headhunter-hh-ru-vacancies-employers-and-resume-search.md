# HeadHunter (hh.ru) Vacancies, Employers & Resume Search: free n8n workflow

A free n8n workflow that runs the [HeadHunter (hh.ru) Vacancies, Employers & Resume Search](https://apify.com/crawlyth-forge/headhunter-vacancies-employers-resumes) Apify Actor and returns `title`, `employerName`, `salaryFrom`, `salaryTo`, `salaryCurrency` and more as clean, deduped rows for Google Sheets or your next node.

- Job: HeadHunter (hh.ru) vacancies, employers & resume search
- Platform: HeadHunter
- Workflow file: [workflows/headhunter-hh-ru-vacancies-employers-and-resume-search.json](../workflows/headhunter-hh-ru-vacancies-employers-and-resume-search.json) (import link: `https://scraperfinder.com/n8n/headhunter-hh-ru-vacancies-employers-and-resume-search.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/headhunter-hh-ru-vacancies-employers-and-resume-search/
- Actor: https://apify.com/crawlyth-forge/headhunter-vacancies-employers-resumes
- Agent skill for the same Actor: https://scraperfinder.com/skills/headhunter-hh-ru-vacancies-employers-and-resume-search/

## What it does

HeadHunter (hh.ru) vacancy search with salary, experience, schedule and region filters, full vacancy pages, employer profiles with ratings and jobs, and public resume catalogues across Russia and the CIS. No account or proxy needed.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | vacancySearch | What to scrape: vacancy search, full vacancy pages, employer profiles with open jobs, or public resume catalogues. |
| `market` | string | no | russia | Country market. Sets the default area and, where possible, the local HeadHunter domain. |
| `area` | string | no | Москва | One or more area names or HeadHunter area IDs, comma-separated. Examples: `Москва`, `Алматы`, `113` (all Russia), `40` (Kazakhstan). Empty = the market's default area. |
| `searchQueries` | array | no | ["python"] | One or more keyword queries. Each query is paginated and, when it exceeds 2,000 results, split by sub-area automatically. |
| `salaryFrom` | integer | no |  | Only vacancies paying at least this amount (vacancy search). In resume mode it is the candidate's minimum expected salary. |
| `salaryTo` | integer | no |  | Resume catalogue mode only: maximum expected salary. hh.ru's vacancy search exposes a minimum salary filter only. |
| `currency` | string | no | RUR | Currency used by the salary filters and stored in salaryCurrency (RUR is normalised to RUB). |
| `onlyWithSalary` | boolean | no | false | Exclude vacancy cards that do not show a salary. |
| `experience` | array | no | [] | Keep vacancies with any of these experience levels. Empty = all levels. |
| `employmentForm` | array | no | [] | Keep vacancies with any of these employment forms. Empty = all forms. |
| `workFormat` | array | no | [] | Keep vacancies with any of these workplace formats. Empty = all formats. |
| `workSchedule` | array | no | [] | Keep vacancies with any of these schedules. Empty = all schedules. |

20 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "area": "1",
  "splitSearch": false,
  "includeDetails": false,
  "maxItems": 25,
  "mode": "vacancySearch"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.6:

| Field | Label |
|---|---|
| `title` | Title |
| `employerName` | Employer Name |
| `salaryFrom` | Salary From |
| `salaryTo` | Salary To |
| `salaryCurrency` | Salary Currency |
| `areaName` | Area Name |
| `experience` | Experience |
| `workFormats` | Work Formats |
| `publishedAt` | Published At |
| `url` | Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/headhunter-hh-ru-vacancies-employers-and-resume-search.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
