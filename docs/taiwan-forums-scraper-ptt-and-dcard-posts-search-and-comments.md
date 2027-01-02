# Taiwan Forums Scraper: PTT & Dcard Posts, Search & Comments: free n8n workflow

A free n8n workflow that runs the [Taiwan Forums Scraper: PTT & Dcard Posts, Search & Comments](https://apify.com/xyrelith-data/taiwan-forums-ptt-dcard-scraper) Apify Actor and returns `platform`, `board`, `forumName`, `likeCount`, `commentCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Taiwan forums scraper
- Platform: Taiwan
- Workflow file: [workflows/taiwan-forums-scraper-ptt-and-dcard-posts-search-and-comments.json](../workflows/taiwan-forums-scraper-ptt-and-dcard-posts-search-and-comments.json) (import link: `https://scraperfinder.com/n8n/taiwan-forums-scraper-ptt-and-dcard-posts-search-and-comments.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/taiwan-forums-scraper-ptt-and-dcard-posts-search-and-comments/
- Actor: https://apify.com/xyrelith-data/taiwan-forums-ptt-dcard-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/taiwan-forums-scraper-ptt-and-dcard-posts-search-and-comments/

## What it does

Scrape Taiwan's PTT and Dcard forums: boards, keyword/author search, articles, posts, comments, pushes and profiles. Filter by board, date, author, IP, NSFW and pinned status.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | pttBoard | What to collect. PTT modes read ptt.cc pages; Dcard modes read Dcard's public JSON API. Detail modes always return the full post and its comments. |
| `pttBoards` | array | no | ["Stock"] | Board names such as Stock, Gossiping, Tech_Job or Baseball, or full board URLs. Used by pttBoard and pttSearch. Board names are case-sensitive. |
| `pttSearchQueries` | array | no | ["台積電"] | One query per line, run inside each PTT board. Plain keywords match titles and bodies; PTT operators work too, for example author:Lime5566 or thread:[新聞]. |
| `pttPostUrls` | array | no | [] | Full ptt.cc article links, one per line (pttPost mode). Accepts www.ptt.cc and ptt.cc. |
| `dcardForums` | array | no | ["talk"] | Forum aliases such as talk, mood, relationship, 3c, stock or food, forum names such as 心情, or forum URLs, used by dcardForum. dcardFeed always reads the all-forum feed. |
| `dcardFeedSort` | string | no | popular | Popular (熱門) or latest (最新) for dcardFeed and dcardForum. |
| `dcardSearchQueries` | array | no | ["台積電"] | Keywords for Dcard post search, one per line (dcardSearch mode). Traditional Chinese keywords match best. |
| `dcardPostUrls` | array | no | [] | Dcard thread links such as `https://www.dcard.tw/f/talk/p/262559678` or numeric post IDs, one per line (dcardPost mode). |
| `dcardForumQuery` | string | no |  | Keep only Dcard forums whose alias, name or description contains this text (dcardForums mode). Leave empty for all forums. |
| `includeContent` | boolean | no | false | List, feed and search modes only look at summary rows by default. Turn this on to open each post and add its full text, media and complete engagement data. |
| `includeComments` | boolean | no | false | Add every PTT push (推/噓/→) or Dcard comment floor. For list, feed and search modes this opens each post. Detail modes always include the full comment set. |
| `commentSort` | string | no | chronological | Chronological floor order (B1, B2, ...) or Dcard's popular order. Dcard returns only its top comments in popular order (usually 3); PTT pushes always stay in floor order. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "maxPages": 1,
  "mode": "pttBoard",
  "maxCommentsPerPost": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.19:

| Field | Label |
|---|---|
| `platform` | Platform |
| `board` | Board |
| `forumName` | Forum Name |
| `title` | Title |
| `author` | Author |
| `createdAt` | Created At |
| `likeCount` | Like Count |
| `commentCount` | Comment Count |
| `url` | Url |

The full dataset has 5 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/taiwan-forums-scraper-ptt-and-dcard-posts-search-and-comments.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
