# Reddit Media Archiver — Download Videos, Galleries & GIFs: free n8n workflow

A free n8n workflow that runs the [Reddit Media Archiver — Download Videos, Galleries & GIFs](https://apify.com/xyrelith-data/reddit-media-downloader) Apify Actor and returns `postTitle`, `subreddit`, `author`, `width`, `height` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Reddit media archiver — download videos, galleries
- Platform: Reddit
- Workflow file: [workflows/reddit-media-archiver-download-videos-galleries-and-gifs.json](../workflows/reddit-media-archiver-download-videos-galleries-and-gifs.json) (import link: `https://scraperfinder.com/n8n/reddit-media-archiver-download-videos-galleries-and-gifs.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/reddit-media-archiver-download-videos-galleries-and-gifs/
- Actor: https://apify.com/xyrelith-data/reddit-media-downloader
- Agent skill for the same Actor: https://scraperfinder.com/skills/reddit-media-archiver-download-videos-galleries-and-gifs/

## What it does

Download Reddit images and videos with metadata. Search by keyword or URL, filter by date, and get hashes, dimensions, duration, codecs, media IDs, author flair and size-aware video renditions.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | subreddits | Pick the source of the posts. Subreddit feeds and user profiles are read newest-first or ranked; exact post URLs are read one by one; Search finds posts by keyword inside the… |
| `subreddits` | array | no | [] | Communities to pull media from. Accepts bare names, r/ handles and full URLs; combine several with a plus sign. Used when 'Where to look' is Subreddit feeds. |
| `usernames` | array | no | [] | Reddit profiles whose submitted posts should be scanned for media. Accepts bare names, u/ handles and profile URLs. Used when 'Where to look' is User profiles. |
| `postUrls` | array | no | [] | Exact Reddit posts to read. Accepts permalinks, redd.it short links, gallery URLs, bare post IDs and direct i.redd.it / v.redd.it links. Used when 'Where to look' is Exact posts. |
| `searchQueries` | array | no | [] | Words or phrases to find in post titles and text, one per line. Search runs inside every subreddit and profile you list; results are filtered and downloaded exactly like a feed. |
| `postedAfter` | string | no |  | Optional earliest post date. Accepts a date like 2026-01-01 or a full ISO timestamp. Applies to feeds and searches. Leave empty for no lower limit. |
| `postedBefore` | string | no |  | Optional latest post date. Accepts a date like 2026-01-31 or a full ISO timestamp. Applies to feeds and searches. Leave empty for no upper limit. |
| `sort` | string | no | hot | How to rank subreddit and profile posts. New is strict newest-first. Top ranks by score inside the chosen time window. Hot blends score and freshness. |
| `time` | string | no | week | How far back Top and Rising look. Ignored by New and Hot. |
| `includeNsfw` | boolean | no | false | Keep posts marked 18+ (NSFW). Off by default. |
| `minScore` | integer | no | 0 | Keep only posts with at least this score (upvotes minus downvotes). Leave at 0 to keep every post. |
| `mediaTypes` | array | no | ["image","gallery","video","gif"] | Which kinds of posts to download. Image is a standalone picture, Gallery is a multi-image post (every slide is saved), Video is a Reddit-hosted video, and GIF covers animated… |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "subreddits": [
    "pics"
  ],
  "sort": "top",
  "mediaTypes": [
    "image",
    "gallery"
  ],
  "maxPostsPerSource": 25,
  "maxFiles": 1
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPostsPerSource` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.5:

| Field | Label |
|---|---|
| `postTitle` | Post Title |
| `mediaType` | Media Type |
| `subreddit` | Subreddit |
| `author` | Author |
| `width` | Width |
| `height` | Height |
| `fileSize` | File Size |
| `sha256` | Sha256 |
| `fileUrl` | File Url |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/reddit-media-archiver-download-videos-galleries-and-gifs.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
