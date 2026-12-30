# Rozee.pk Jobs: Search, City, Category & Company: free n8n workflow

A free n8n workflow that runs the [Rozee.pk Jobs: Search, City, Category & Company](https://apify.com/xyrelith-data/rozee-pk-jobs-search-full-details) Apify Actor and returns `title`, `companyName`, `city`, `salaryText`, `experienceText` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Rozee.pk jobs
- Platform: Rozee.pk
- Workflow file: [workflows/rozee-pk-jobs-search-city-category-and-company.json](../workflows/rozee-pk-jobs-search-city-category-and-company.json) (import link: `https://scraperfinder.com/n8n/rozee-pk-jobs-search-city-category-and-company.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/rozee-pk-jobs-search-city-category-and-company/
- Actor: https://apify.com/xyrelith-data/rozee-pk-jobs-search-full-details
- Agent skill for the same Actor: https://scraperfinder.com/skills/rozee-pk-jobs-search-city-category-and-company/

## Watch the Short

- [Your job market sheet needs a refresh](https://www.youtube.com/shorts/3_rjYChQsM4)

## What it does

Scrape Rozee.pk jobs by keyword, city, category, company or URL. Filter by experience, career level, salary, job type and date; get full descriptions, skills, education, employer and apply links.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | keywordSearch | What to scrape. keywordSearch searches job titles/skills, citySearch browses a city, categorySearch browses Rozee's functional-area pages, companySearch browses one or more… |
| `searchQueries` | array | no |  | Keywords for keywordSearch (required there): job titles, skills or employer names such as 'python developer' or 'accountant'. Each keyword is searched separately. |
| `cities` | array | no |  | City names or Rozee city IDs (e.g. Lahore, Karachi, Islamabad, 1185). Required for citySearch; in keywordSearch, categorySearch and companySearch every entry is applied as a city… |
| `categories` | array | no |  | Category labels for categorySearch, e.g. Sales & Business Development, Accounts, Finance & Financial Services, Data Science, Human Resources, Marketing, Retail, Project… |
| `companies` | array | no |  | Company names or company page URLs for companySearch, e.g. Systems Limited or `https://www.rozee.pk/company/systems-limited1.` Each employer is searched separately. |
| `jobUrls` | array | no |  | Job URLs or numeric Rozee job IDs for jobDetail, e.g. `https://www.rozee.pk/backend-python-django-developer-lahore-jobs-2003158,` /job/detail/2003158, /j2003158 or 2003158. |
| `industry` | string | no |  | Keep jobs from one Rozee industry. Leave on Any industry for no industry filter. |
| `functionalArea` | string | no |  | Keep jobs from one Rozee functional area. Leave on Any functional area for no filter. |
| `careerLevel` | string | no |  | Keep jobs at one career level. Leave on Any level for no filter. |
| `experience` | string | no |  | Keep jobs that Rozee lists with this exact experience band (not a minimum). Leave on Any experience for no filter. |
| `employmentType` | string | no |  | Keep full-time/permanent or contract jobs. Leave on Any type for no filter. |
| `gender` | string | no |  | Keep jobs with this employer gender preference. Leave on Any preference for no filter. |

6 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQueries": [
    "python developer"
  ],
  "maxItems": 25,
  "includeJobDetails": false,
  "mode": "keywordSearch"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.12:

| Field | Label |
|---|---|
| `title` | Title |
| `companyName` | Company Name |
| `city` | City |
| `salaryText` | Salary Text |
| `experienceText` | Experience Text |
| `careerLevel` | Career Level |
| `postedDate` | Posted Date |
| `jobUrl` | Job Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/rozee-pk-jobs-search-city-category-and-company.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
