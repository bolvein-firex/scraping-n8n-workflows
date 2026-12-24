# RateMDs, Healthgrades & Therapist Directory Review Finder: free n8n workflow

A free n8n workflow that runs the [RateMDs, Healthgrades & Therapist Directory Review Finder](https://apify.com/dataspryva/ratemds-patient-review-and-practice-finder) Apify Actor and returns `source`, `name`, `providerName`, `rating`, `reviewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: RateMDs, healthgrades
- Platform: RateMDs,
- Workflow file: [workflows/ratemds-patient-review-and-practice-finder.json](../workflows/ratemds-patient-review-and-practice-finder.json) (import link: `https://scraperfinder.com/n8n/ratemds-patient-review-and-practice-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/ratemds-patient-review-and-practice-finder/
- Actor: https://apify.com/dataspryva/ratemds-patient-review-and-practice-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/ratemds-patient-review-and-practice-finder/

## Watch the Short

- [Your cardiologist review sheet, ready to sort](https://www.youtube.com/shorts/wLv0kE08pBI)

## What it does

Find doctors and therapists on RateMDs, Healthgrades, Psychology Today, BetterHelp, Talkspace, NPPES NPI Registry, Open Path Collective and Mental Health Match by specialty, location or name: ratings, reviews, credentials, specialties, languages and contacts.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Pick the directory to scrape, or leave on Auto to detect it from pasted profile URLs (defaults to RateMDs). Legacy `platform` inputs are mapped automatically. |
| `mode` | string | no | search | What to fetch. `search` and `bySpecialty` work across directories; `doctorProfile`/`byUrl` fetch profiles or listing URLs; `practiceSearch`/`practiceProfile` are RateMDs-only. |
| `searchQuery` | string | no |  | Name, keyword, condition or NPI number for sources that support text search (RateMDs, NPI, Open Path). Leave empty for location/category browsing. |
| `specialty` | string | no |  | Medical specialty or mental-health issue to browse or filter. Options cover RateMDs, Zocdoc/Healthgrades, BetterHelp, Talkspace and NPPES taxonomies. |
| `category` | string | no | therapists | Which Psychology Today directory to crawl: therapists, psychiatrists, group practices or treatment/rehab centers. |
| `states` | array | no | [] | US state slugs to crawl (used by Psychology Today; the first state is used by Mental Health Match). Leave empty to default to New York. |
| `location` | string | no |  | Legacy location such as 'New York' or 'Toronto, ON'. Structured state/city take precedence. |
| `state` | string | no |  | Two-letter code or full name, e.g. 'ny', 'ca', 'New York'. |
| `city` | string | no |  | City name or slug, e.g. 'New York' or 'new-york'. |
| `postalCode` | string | no |  | ZIP/postal code (used by NPPES NPI Registry searches). |
| `country` | string | no |  | Country filter for doctor or practice searches. |
| `gender` | string | no | any | Filter by provider gender where the source publishes it (RateMDs, Zocdoc, Healthgrades, Talkspace, NPI). |

19 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "searchQuery": "cardiologist",
  "maxItems": 3,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviews` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.1.1:

| Field | Label |
|---|---|
| `source` | Source |
| `entityId` | Entity Id |
| `name` | Name |
| `providerName` | Provider Name |
| `practiceName` | Practice Name |
| `specialty` | Specialty |
| `city` | City |
| `state` | State |
| `rating` | Rating |
| `reviewCount` | Review Count |
| `url` | Url |
| `profileUrl` | Profile Url |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `entityId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/ratemds-patient-review-and-practice-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
