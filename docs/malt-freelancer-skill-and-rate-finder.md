# Freelancer Rates & Profiles: Malt, Toptal, PeoplePerHour: free n8n workflow

A free n8n workflow that runs the [Freelancer Rates & Profiles: Malt, Toptal, PeoplePerHour](https://apify.com/dataspryva/malt-freelancer-skill-and-rate-finder) Apify Actor and returns `source`, `name`, `headline`, `avgRating`, `reviewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Freelancer rates
- Platform: Freelancer
- Workflow file: [workflows/malt-freelancer-skill-and-rate-finder.json](../workflows/malt-freelancer-skill-and-rate-finder.json) (import link: `https://scraperfinder.com/n8n/malt-freelancer-skill-and-rate-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/malt-freelancer-skill-and-rate-finder/
- Actor: https://apify.com/dataspryva/malt-freelancer-skill-and-rate-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/malt-freelancer-skill-and-rate-finder/

## Watch the Short

- [Compare freelancer rates before you hire](https://www.youtube.com/shorts/jCNSmoFHv4s)

## What it does

Find freelancers by skill, role, rate and country on Malt, Toptal, PeoplePerHour, Codeable and SoundBetter, with hourly rates, skills, ratings, availability, completed projects, languages, services and job listings.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchFreelancers | What to search or fetch. Canonical modes are shared across sources; legacy source mode names (browseDevelopers, developerProfile, searchDevelopers, browseBySkill, byProfiles… |
| `source` | string | no | auto | Which marketplace to query. `auto` detects the site from pasted URLs and otherwise uses Malt (keeping old saved tasks unchanged). |
| `searchQuery` | string | no |  | Skill, role or keyword to search for, e.g. `react`, `python developer`, `logo design`, `vocalist`. Used in search modes. |
| `searchQueries` | array | no | [] | Optional list of extra queries searched after `searchQuery`. Each query is searched separately and results are de-duplicated, e.g. ["react", "typescript", "node.js"]. |
| `location` | string | no |  | Only keep records matching this city, region, country or timezone, e.g. `Paris`, `Berlin`, `Spain`, `Europe`. |
| `profileUrls` | array | no | [] | Profile, job, project or resume URLs, slugs or IDs from any supported source. The source is auto-detected from the host when `source=auto`. |
| `country` | string | no |  | Only include freelancers, services or jobs located in / matching this country. Values are ISO 3166-1 alpha-2 codes. Leave empty for all countries. |
| `market` | string | no | de | Which Malt marketplace to search (Malt only). This also sets the profile URL domain and the search API country filter. |
| `minRate` | number | no |  | Only include records whose primary rate/price is at or above this amount. Malt uses the daily rate in EUR; profile sources use the hourly rate, pricing rate or daily rate… |
| `maxRate` | number | no |  | Only include records whose primary rate/price is at or below this amount. Same units as `minRate`. Records without a rate field are not excluded. |
| `minRating` | number | no |  | Only include freelancers with an average client rating at or above this value (0-5). Leave empty to include all; freelancers without a rating are not excluded. |
| `minReviews` | integer | no |  | Only include freelancers with at least this many client reviews. Leave empty to include all; freelancers without reviews are not excluded. |

35 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "python developer",
  "location": "Berlin",
  "maxItems": 25,
  "maxPages": 1,
  "mode": "searchFreelancers"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.3:

| Field | Label |
|---|---|
| `source` | Source |
| `profileId` | Profile Id |
| `name` | Name |
| `headline` | Headline |
| `dailyRateEur` | Daily Rate Eur |
| `currency` | Currency |
| `avgRating` | Avg Rating |
| `reviewCount` | Review Count |
| `experienceLevel` | Experience Level |
| `experienceYears` | Experience Years |
| `location` | Location |
| `country` | Country |
| `languages` | Languages |
| `skills` | Skills |
| `availabilityStatus` | Availability Status |
| `verified` | Verified |
| `market` | Market |
| `profileUrl` | Profile Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/malt-freelancer-skill-and-rate-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
