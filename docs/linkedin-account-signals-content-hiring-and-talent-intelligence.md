# LinkedIn Account Signals: Content, Hiring & Talent Intelligence: free n8n workflow

A free n8n workflow that runs the [LinkedIn Account Signals: Content, Hiring & Talent Intelligence](https://apify.com/crawlyth-forge/account-signals-intelligence) Apify Actor and returns `sourceName`, `companyName`, `whyNowScore`, `pathScore`, `matchScore` and more as clean, deduped rows for Google Sheets or your next node.

- Job: LinkedIn account signals
- Platform: LinkedIn
- Workflow file: [workflows/linkedin-account-signals-content-hiring-and-talent-intelligence.json](../workflows/linkedin-account-signals-content-hiring-and-talent-intelligence.json) (import link: `https://scraperfinder.com/n8n/linkedin-account-signals-content-hiring-and-talent-intelligence.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/linkedin-account-signals-content-hiring-and-talent-intelligence/
- Actor: https://apify.com/crawlyth-forge/account-signals-intelligence
- Agent skill for the same Actor: https://scraperfinder.com/skills/linkedin-account-signals-content-hiring-and-talent-intelligence/

## What it does

Analyze public LinkedIn account signals: company posts, hiring, employee growth, job function and seniority mix, x-ray people and news. Get evidence-backed account intelligence without login.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | accountBrief | What to build: a content benchmark, account brief, hiring pulse, people-change watchlist, warm paths, buying committee, talent map or skill map. |
| `companyUrls` | array | no | [] | LinkedIn company URLs, showcase URLs or bare slugs, for example `https://www.linkedin.com/company/stripe/.` Used by contentBenchmark, accountBrief, hiringPulse and buyingCommittee. |
| `profileUrls` | array | no | [] | LinkedIn public profile URLs or bare /in/ slugs. Used by contentBenchmark and peopleChanges. |
| `companyDomains` | array | no | [] | Website domains to resolve to a public LinkedIn company page, for example stripe.com. Used by accountBrief. |
| `companyIds` | array | no | [] | Numeric LinkedIn company IDs for hiringPulse when you already know them. Company URLs are resolved automatically. |
| `companyNames` | array | no | [] | Company names for buyingCommittee x-ray searches when no company URL is available. |
| `maxPostsPerSource` | integer | no | 10 | contentBenchmark: maximum posts to analyse per company or profile. Public pages expose up to 10 company posts and up to 50 profile posts. |
| `postedAfter` | string | no |  | contentBenchmark: keep posts published at or after this date (ISO 8601, for example 2026-01-01). |
| `postedBefore` | string | no |  | contentBenchmark: keep posts published at or before this date (ISO 8601). |
| `includeReposts` | boolean | no | false | contentBenchmark: include reposted items in the post list and statistics. |
| `minReactions` | integer | no | 0 | contentBenchmark: drop posts whose public reaction count is below this number. Posts without a visible reaction count are dropped when this is set. |
| `maxPosts` | integer | no | 10 | accountBrief: maximum recent public posts to include in the content signals. |

26 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "companyUrls": [
    "https://www.linkedin.com/company/stripe/"
  ],
  "maxPostsPerSource": 3,
  "maxPosts": 25,
  "maxPathsPerTarget": 3,
  "maxPeoplePerCompany": 10,
  "maxPeople": 10,
  "sampleSize": 20,
  "maxItems": 10,
  "mode": "accountBrief"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPosts` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.10:

| Field | Label |
|---|---|
| `sourceName` | Source Name |
| `companyName` | Company Name |
| `fullName` | Full Name |
| `postText` | Post Text |
| `openRolesTotal` | Open Roles Total |
| `newRoles24h` | New Roles24h |
| `whyNowScore` | Why Now Score |
| `changeType` | Change Type |
| `pathScore` | Path Score |
| `matchScore` | Match Score |
| `skill` | Skill |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/linkedin-account-signals-content-hiring-and-talent-intelligence.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
