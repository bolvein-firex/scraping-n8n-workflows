# Instagram Posts & Reels Data Scraper: free n8n workflow

A free n8n workflow that runs the [Instagram Posts & Reels Data Scraper](https://apify.com/dataspryva/instagram-posts-and-reels-data-scraper) Apify Actor and returns `status`, `post_url`, `username`, `like_count`, `comment_count` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Instagram posts and Reels data
- Platform: Instagram
- Workflow file: [workflows/instagram-posts-and-reels-data-scraper.json](../workflows/instagram-posts-and-reels-data-scraper.json) (import link: `https://scraperfinder.com/n8n/instagram-posts-and-reels-data-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/instagram-posts-and-reels-data-scraper/
- Actor: https://apify.com/dataspryva/instagram-posts-and-reels-data-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/instagram-posts-and-reels-data-scraper/

## Watch the Short

- [Stop copying Instagram posts by hand](https://www.youtube.com/shorts/-nIeo_RmQdw)

## What it does

Scrape public Instagram posts, Reels, IGTV and carousels from a list of links, no login. Get caption, hashtags, author, photo and video links, likes, comments, video plays, location and music. Export to Excel, CSV or JSON.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `post_urls` | array | yes |  | Instagram post, reel or IGTV URLs to scrape. Accepts /p/, /reel/, /reels/, /tv/, and canonical username/p/shortcode formats. Duplicates are silently de-duplicated. |
| `cookies` | string | no |  | Optional. Leave empty to scrape anonymously. Paste your own Instagram cookies in JSON format to also retry age-restricted and login-protected posts with your account; posts your… |

Starter input (edit it in **Configure input**):

```json
{
  "post_urls": [
    "https://www.instagram.com/p/Dew5IIlNfMW/"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 0.0.9:

| Field | Label |
|---|---|
| `status` | Status |
| `post_url` | Post URL |
| `username` | Username |
| `author_meta` | Author |
| `media_type` | Type |
| `like_count` | Likes |
| `comment_count` | Comments |
| `pub_date` | Published |
| `caption` | Caption |
| `thumbnail_url` | Thumbnail |

The full dataset has 15 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/instagram-posts-and-reels-data-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
