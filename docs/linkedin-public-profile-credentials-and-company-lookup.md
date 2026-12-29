# LinkedIn Public Profile Credentials & Company Lookup: free n8n workflow

A free n8n workflow that runs the [LinkedIn Public Profile Credentials & Company Lookup](https://apify.com/xyrelith-data/linkedin-public-profile-credentials-and-company) Apify Actor and returns `name`, `headline`, `location`, `currentTitle`, `followersCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: LinkedIn public profile credentials
- Platform: LinkedIn
- Workflow file: [workflows/linkedin-public-profile-credentials-and-company-lookup.json](../workflows/linkedin-public-profile-credentials-and-company-lookup.json) (import link: `https://scraperfinder.com/n8n/linkedin-public-profile-credentials-and-company-lookup.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/linkedin-public-profile-credentials-and-company-lookup/
- Actor: https://apify.com/xyrelith-data/linkedin-public-profile-credentials-and-company
- Agent skill for the same Actor: https://scraperfinder.com/skills/linkedin-public-profile-credentials-and-company-lookup/

## What it does

Look up public LinkedIn profiles by URL or username and get work history, education, skills, languages, certifications, publications, recommendations, recent posts, and the current employer's company details. No login or cookies needed.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `profileUrls` | array | yes |  | LinkedIn profile URLs (`https://www.linkedin.com/in/username`) or bare usernames. Public profiles work best; normal profiles may require the anti-bot fallback. |
| `enrichCompany` | boolean | no | true | Fetch the current employer's public LinkedIn company page for extra detail (followers, offices, affiliated pages, similar pages, updates, founded, tagline, size, industry… |
| `maxPosts` | integer | no | 10 | Maximum number of recent public posts to include per profile. Set 0 to skip posts. |
| `pacing` | string | no | balanced | How long to wait between profiles. Use a slower pacing for large runs if LinkedIn starts refusing requests. |
| `useUnblocker` | boolean | no | true | Allow the final anti-bot fallback after LinkedIn returns a real block (999/403 or a sign-up wall). Profiles that load directly never use it. |
| `proxyConfiguration` | object | no |  | Optional Apify proxy used as a middle rung before the anti-bot fallback. Leave empty to go straight from a direct request to the fallback only when blocked. |

Starter input (edit it in **Configure input**):

```json
{
  "profileUrls": [
    "https://www.linkedin.com/in/williamhgates"
  ],
  "enrichCompany": false,
  "maxPosts": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPosts` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.1:

| Field | Label |
|---|---|
| `name` | Name |
| `headline` | Headline |
| `location` | Location |
| `currentTitle` | Current Title |
| `currentCompany` | Company Data |
| `followersCount` | Followers |
| `connectionsCount` | Connections |
| `dataQuality` | Data Quality |
| `profileUrl` | Profile URL |

The full dataset has 18 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/linkedin-public-profile-credentials-and-company-lookup.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
