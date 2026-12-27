# Udemy Course Catalog & Instructor Finder: free n8n workflow

A free n8n workflow that runs the [Udemy Course Catalog & Instructor Finder](https://apify.com/xyrelith-data/udemy-course-catalog-and-rating-finder) Apify Actor and returns `title`, `primaryInstructor`, `avgRating`, `price`, `discountPrice` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Udemy course catalog
- Platform: Udemy
- Workflow file: [workflows/udemy-course-catalog-and-instructor-finder.json](../workflows/udemy-course-catalog-and-instructor-finder.json) (import link: `https://scraperfinder.com/n8n/udemy-course-catalog-and-instructor-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/udemy-course-catalog-and-instructor-finder/
- Actor: https://apify.com/xyrelith-data/udemy-course-catalog-and-rating-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/udemy-course-catalog-and-instructor-finder/

## What it does

Scrape Udemy courses by keyword, category, topic, URL, or instructor. Get prices, discounts, ratings, subscribers, curriculum, outcomes, captions, badges, and instructor profiles.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to collect from Udemy. |
| `searchQueries` | array | no | ["python"] | Keywords to search for (mode=search). Add several queries to widen coverage. |
| `category` | string | no | any | Top-level Udemy category to browse (mode=browse). Ignored when a subcategory is selected. |
| `subcategory` | string | no | any | Narrower subcategory to browse (mode=browse). Takes precedence over the category. |
| `topics` | array | no | [] | Topic slugs or URLs to browse, e.g. `python` or `https://www.udemy.com/topic/excel/` (mode=browse). |
| `browseUrls` | array | no | [] | Category, subcategory, or topic URLs to browse and merge (mode=browse). |
| `courseUrls` | array | no | ["complete-python-bootcamp"] | Course URLs, slugs, or numeric IDs (mode=byCourseUrls), e.g. `complete-python-bootcamp`. |
| `instructorIds` | array | no | [] | Instructor usernames, profile URLs, or numeric IDs (mode=byInstructors). |
| `level` | string | no | any | Only return courses at this difficulty level (search and browse). |
| `price` | string | no | any | Only return free or paid courses (search and browse). |
| `language` | string | no | any | Only return courses taught in this language (search and browse). |
| `minAverageRating` | number | no |  | Only return courses rated at or above this value, e.g. 4.5 (search and browse). |

12 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "byCourseUrls",
  "maxItems": 25,
  "includeCurriculum": false,
  "includeInstructorProfile": false
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `title` | Title |
| `primaryInstructor` | Primary Instructor |
| `avgRating` | Avg Rating |
| `numSubscribers` | Num Subscribers |
| `price` | Price |
| `discountPrice` | Discount Price |
| `level` | Level |
| `contentLengthMin` | Content Length Min |
| `url` | Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/udemy-course-catalog-and-instructor-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
