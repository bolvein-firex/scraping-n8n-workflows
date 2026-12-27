# Booking.com Guest Reviews & Category Scores Extractor: free n8n workflow

A free n8n workflow that runs the [Booking.com Guest Reviews & Category Scores Extractor](https://apify.com/xyrelith-data/booking-reviews-scraper-v2) Apify Actor and returns `hotelName`, `reviewScore`, `reviewDate`, `reviewTitle`, `likedText` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Booking.com guest reviews scraper
- Platform: Booking.com
- Workflow file: [workflows/booking-com-guest-reviews-and-category-scores-extractor.json](../workflows/booking-com-guest-reviews-and-category-scores-extractor.json) (import link: `https://scraperfinder.com/n8n/booking-com-guest-reviews-and-category-scores-extractor.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/booking-com-guest-reviews-and-category-scores-extractor/
- Actor: https://apify.com/xyrelith-data/booking-reviews-scraper-v2
- Agent skill for the same Actor: https://scraperfinder.com/skills/booking-com-guest-reviews-and-category-scores-extractor/

## What it does

Extract every guest review from Booking.com properties by hotel URL or hotel ID, with scores, liked and disliked text, reviewer and stay details, photos, replies, category subscores, city ranges and live filter counts.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | reviews | reviews = review records only; summary = one summary record per hotel; both = summary plus reviews. |
| `maxReviewsPerHotel` | integer | no | 100 | Upper bound for review records per hotel. Booking returns 25 reviews per request; the actor paginates until this limit, the end of the history, or the reviewsSince cutoff. |
| `includeTravelerTypeScores` | boolean | no | false | Add per-traveler-type score breakdowns to summary records. Costs 5 extra summary requests per hotel. |
| `hotelUrls` | array | no | ["`https://www.booking.com/hotel/it/artemide.en-gb.html"]` | Hotel pages such as `https://www.booking.com/hotel/it/artemide.en-gb.html.` Any country path and language edition is accepted. You can mix URLs and numeric IDs. |
| `hotelIds` | array | no | [] | Booking.com hotel IDs (the number in the property data, e.g. 80051). IDs are resolved to the hotel name, city and reviews. |
| `maxHotels` | integer | no | 25 | Stop after this many resolved hotels from the combined URL and ID list. |
| `sortBy` | string | no | most_relevant | Booking's own review order. |
| `scoreBand` | string | no | all | Booking's live review-score band. |
| `travelerType` | string | no | all | Who stayed: families, couples, solo travellers, groups or business travellers. |
| `reviewLanguage` | string | no | ALL | Language the guest wrote in (ISO 639-1). Live counts per language are in the summary record. |
| `timeOfYear` | string | no | all | Season of the stay, based on the review's check-in date. |
| `topicKeywords` | array | no | [] | Only reviews that Booking tags with these topics. Valid names: breakfast, location, room, clean, bar, restaurant, spa, bed, dinner, suite, view, bathroom, quiet, noise, shower… |

3 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxReviewsPerHotel": 25,
  "maxHotels": 1,
  "sortBy": "newest_first"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxReviewsPerHotel` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.6:

| Field | Label |
|---|---|
| `hotelName` | Hotel Name |
| `reviewScore` | Review Score |
| `reviewDate` | Review Date |
| `reviewTitle` | Review Title |
| `likedText` | Liked Text |
| `reviewerCountryName` | Reviewer Country Name |
| `travelerType` | Traveler Type |
| `roomTypeName` | Room Type Name |
| `helpfulVotes` | Helpful Votes |

The full dataset has 50 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `reviewId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/booking-com-guest-reviews-and-category-scores-extractor.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
