# Google Workspace, Atlassian, Monday & More App Review Extractor: free n8n workflow

A free n8n workflow that runs the [Google Workspace, Atlassian, Monday & More App Review Extractor](https://apify.com/nimbryxo-studio/google-workspace-marketplace-app-review-extractor) Apify Actor and returns `source`, `appName`, `rating`, `reviewTitle`, `reviewText` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google workspace, atlassian, monday scraper
- Platform: Google
- Workflow file: [workflows/google-workspace-marketplace-app-review-extractor-by-app-id.json](../workflows/google-workspace-marketplace-app-review-extractor-by-app-id.json) (import link: `https://scraperfinder.com/n8n/google-workspace-marketplace-app-review-extractor-by-app-id.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-workspace-marketplace-app-review-extractor-by-app-id/
- Actor: https://apify.com/nimbryxo-studio/google-workspace-marketplace-app-review-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-workspace-marketplace-app-review-extractor-by-app-id/

## Watch the Short

- [Read reviews before choosing your inventory app](https://www.youtube.com/shorts/HsSSxfYWOAk)

## What it does

Extract public reviews from Google Workspace, Atlassian, monday.com, Shopify, Chrome, Wix, Xero, Zoho, Sage and WordPress.org apps by ID or URL: stars, text, dates, reviewers, helpful votes, hosting, replies, app context and filters.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `appIds` | array | no |  | One or more Google Workspace Marketplace apps. Paste numeric App IDs (e.g. 539341275670) or full app URLs. Duplicate IDs are removed automatically. |
| `sortBy` | string | no | MostRelevant | Most relevant and Most helpful use Google's helpful ranking. Newest uses the date ranking. Highest rated and Lowest rated sort the fetched reviews in the actor; increase Max… |
| `reviewLanguage` | string | no | en | The Marketplace serves reviews one language at a time. Pick a language for a complete slice, or All languages for the mixed stream the site shows under 'All languages'. |
| `minRating` | integer | no |  | Only include reviews with this rating or higher (1-5). Leave empty for all ratings. |
| `maxRating` | integer | no |  | Only include reviews with this rating or lower (1-5). Use 2 to collect complaints only. Leave empty for all ratings. |
| `sinceDate` | string | no |  | Only reviews posted on or after this date. Use an ISO date (2026-01-01), an ISO datetime, or a relative period such as '30 days', '2 weeks' or '6 months'. |
| `untilDate` | string | no |  | Only reviews posted on or before this date. Use an ISO date (2026-12-31) or an ISO datetime. A bare date includes the whole day. |
| `reviewKeyword` | string | no |  | Case-insensitive text that must appear in the review. Useful for complaints, feature names or product terms. Leave empty for all reviews. |
| `maxItems` | integer | no | 100 | Maximum number of reviews to save across all apps. |
| `maxReviewsPerApp` | integer | no | 2000 | Maximum reviews to save for any single app. Raise this to scan deeper for sparse filters or rating sorts. |

Starter input (edit it in **Configure input**):

```json
{
  "appIds": [
    "539341275670"
  ],
  "maxItems": 25,
  "maxReviewsPerApp": 3
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 3.0.1:

| Field | Label |
|---|---|
| `source` | Source |
| `reviewId` | Review ID |
| `appName` | App |
| `appId` | App ID |
| `rating` | Stars |
| `reviewTitle` | Title |
| `reviewText` | Review |
| `reviewDate` | Date |
| `reviewerName` | Reviewer |
| `reviewerNameInitials` | Reviewer initials |
| `helpfulCount` | Helpful |
| `hosting` | Hosting |
| `hasDeveloperReply` | Reply |
| `reviewLanguage` | Language |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `reviewId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-workspace-marketplace-app-review-extractor-by-app-id.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
