# Google Store Ratings & ResellerRatings Merchant Reviews: free n8n workflow

A free n8n workflow that runs the [Google Store Ratings & ResellerRatings Merchant Reviews](https://apify.com/crawlyth-forge/google-store-ratings) Apify Actor and returns `source`, `storeName`, `storeDomain`, `storeRating`, `reviewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google store ratings
- Platform: Google
- Workflow file: [workflows/google-store-ratings-and-resellerratings-merchant-reviews.json](../workflows/google-store-ratings-and-resellerratings-merchant-reviews.json) (import link: `https://scraperfinder.com/n8n/google-store-ratings-and-resellerratings-merchant-reviews.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-store-ratings-and-resellerratings-merchant-reviews/
- Actor: https://apify.com/crawlyth-forge/google-store-ratings
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-store-ratings-and-resellerratings-merchant-reviews/

## What it does

Check online store reputation with Google's About this store ratings, star histograms, Top Quality Store badges and topic sentiment by domain and country, plus ResellerRatings, Trustburn and ProductReview.com.au merchant scores, categories and reviews.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | auto | Which site to read. Auto detects pasted store URLs and plain domains go to Google; name searches default to ResellerRatings. |
| `mode` | string | no | auto | Lookup opens the specific stores in storeDomains or URLs. Search finds stores by name on ResellerRatings, Trustburn or ProductReview.com.au. |
| `storeDomains` | array | no | ["bestbuy.com"] | Store domains, URLs or source slugs to look up, e.g. bestbuy.com, `https://www.resellerratings.com/store/Newegg` or a ProductReview.com.au listing URL. |
| `searchQuery` | string | no |  | Store or merchant name or domain to search when mode is search. Legacy ResellerRatings searchQuery inputs use this field. |
| `country` | string | no | us | Google Shopping market used for Google store pages. It controls which country's Google store entity, rating and reviews are read; other sources use their own market. |
| `language` | string | no | en | Interface language for Google store pages. Review text is written by customers and is not translated; other sources are English or their own locale. |
| `reviewSort` | string | no | mostHelpful | Order for returned reviews. Google supports most helpful and most recent server-side; the highest and lowest rated options sort the reviews collected for each store. |
| `starRating` | string | no | all | Only return reviews with this star rating across all sources. Choose All star ratings to keep every rating. |
| `reviewPeriod` | string | no | allTime | Only return reviews written in this period across all sources. |
| `reviewTopic` | string | no | all | Google only: read reviews Google tagged with a topic. Topics are store-specific; the available ones are returned in reviewTopics. |
| `maxReviews` | integer | no | 50 | Maximum reviews to collect for each store. Set 0 to return store profiles only, without reviews. |
| `maxItems` | integer | no | 50 | Maximum output records to emit: stores or merchants in store mode, reviews in reviews mode. Also caps search results. |

1 more optional field on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxReviews": 25,
  "maxItems": 20,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviews` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.5:

| Field | Label |
|---|---|
| `source` | Source |
| `storeName` | Store Name |
| `storeDomain` | Store Domain |
| `storeRating` | Store Rating |
| `reviewCount` | Review Count |
| `topQualityStore` | Top Quality Store |
| `country` | Country |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-store-ratings-and-resellerratings-merchant-reviews.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
