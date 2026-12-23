# Instagram Profile Scraper - Bio & Posts: free n8n workflow

A free n8n workflow that runs the [Instagram Profile Scraper - Bio & Posts](https://apify.com/dataspryva/instagram-profile-scraper-bio-and-posts) Apify Actor and returns `username`, `post_url`, `like_count`, `comment_count`, `author_meta.followers_count` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Instagram profile scraper
- Platform: Instagram
- Workflow file: [workflows/instagram-profile-scraper-bio-and-posts.json](../workflows/instagram-profile-scraper-bio-and-posts.json) (import link: `https://scraperfinder.com/n8n/instagram-profile-scraper-bio-and-posts.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/instagram-profile-scraper-bio-and-posts/
- Actor: https://apify.com/dataspryva/instagram-profile-scraper-bio-and-posts
- Agent skill for the same Actor: https://scraperfinder.com/skills/instagram-profile-scraper-bio-and-posts/

## Watch the Short

- [Build your creator shortlist from public profiles](https://www.youtube.com/shorts/nzKBrC6H3rc)

## What it does

Scrape public Instagram profiles from a list of usernames: bio, followers, following, post count, verified badge and bio links. Add recent posts with captions, hashtags, likes and comments. Export to Excel, CSV or JSON.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `usernames` | array | yes |  | Instagram profiles to scrape. Each entry can be a username (with or without @) or a profile link such as `https://www.instagram.com/natgeo/.` Each profile is scraped in turn. |
| `maxPosts` | integer | no | 12 | Maximum number of posts to extract per profile (after the date and pinned-post filters below). Set to 0 to only extract profile data without posts. |
| `newerThan` | string | no |  | Skip posts published before this date. Leave empty for no date filter. Must be a date from 2000-01-01 up to the day before the run. |
| `skipPinnedPosts` | boolean | no | false | Leave out the posts a profile has pinned to the top of its grid. A pinned post that is also the newest post cannot be recognised and stays in. |
| `cookies` | string | no |  | Optional. Leave empty to scrape public profiles without signing in. Paste your own Instagram cookies in JSON format to also scrape private profiles your account follows and… |

Starter input (edit it in **Configure input**):

```json
{
  "usernames": [
    "instagram"
  ],
  "maxPosts": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPosts` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 0.0.10:

| Field | Label |
|---|---|
| `username` | Username |
| `post_url` | Post URL |
| `media_type` | Type |
| `caption` | Caption |
| `like_count` | Likes |
| `comment_count` | Comments |
| `pub_date` | Published |
| `media_count` | Media Count |
| `thumbnail_url` | Thumbnail |
| `status` | Status |
| `author_meta.full_name` | Name |
| `author_meta.followers_count` | Followers |
| `author_meta.is_verified` | Verified |
| `author_meta.is_business` | Business |
| `author_meta.category` | Author meta.category |

The full dataset has 15 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/instagram-profile-scraper-bio-and-posts.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
