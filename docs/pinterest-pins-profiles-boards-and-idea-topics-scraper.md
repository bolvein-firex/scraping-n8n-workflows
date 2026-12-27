# Pinterest Pins, Profiles, Boards & Idea Topics Scraper: free n8n workflow

A free n8n workflow that runs the [Pinterest Pins, Profiles, Boards & Idea Topics Scraper](https://apify.com/nimbryxo-studio/pinterest-pins-profiles-boards-and-idea-topics) Apify Actor and returns `title`, `description`, `creatorFollowerCount`, `commentCount`, `likeCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Pinterest pins, profiles, boards scraper
- Platform: Pinterest
- Workflow file: [workflows/pinterest-pins-profiles-boards-and-idea-topics-scraper.json](../workflows/pinterest-pins-profiles-boards-and-idea-topics-scraper.json) (import link: `https://scraperfinder.com/n8n/pinterest-pins-profiles-boards-and-idea-topics-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/pinterest-pins-profiles-boards-and-idea-topics-scraper/
- Actor: https://apify.com/nimbryxo-studio/pinterest-pins-profiles-boards-and-idea-topics
- Agent skill for the same Actor: https://scraperfinder.com/skills/pinterest-pins-profiles-boards-and-idea-topics-scraper/

## What it does

Collect Pinterest Pins, creator profiles, boards, board sections, idea topics, and search results in one cookieless actor, with filters for minimum saves, creator followers, verified accounts, shoppable Pins, and image-only results.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchPins | Choose the Pinterest use case. Every mode uses public Pinterest data and needs no login. |
| `startUrls` | array | no | [] | Mixed public Pinterest links for mode=`auto`. Unambiguous Pin, profile, board, board-section, idea, and search links are routed to the matching collector; unsupported links are… |
| `keywords` | array | no | [] | Words or phrases for search modes, for example `minimalist kitchen`. |
| `pinUrls` | array | no | [] | Public Pinterest Pin links or numeric IDs. Used by mode=`pinDetail` and `comments`. Opaque e1_ IDs from feeds are list-only and cannot be opened directly. |
| `usernames` | array | no | [] | Pinterest usernames, @usernames, or public profile links. |
| `boardUrls` | array | no | [] | Public board links, `username/board-name` paths, or a section link such as `https://www.pinterest.com/krity_s/home-decor/mens/`. |
| `ideaUrls` | array | no | [] | Public Pinterest idea-topic links, for example `https://www.pinterest.com/ideas/beauty/935541271955/`. |
| `ideaSlugs` | array | no | [] | Idea topic path pairs such as `beauty/935541271955`. Used when `mode=ideas`. |
| `maxItems` | integer | no | 50 | Maximum rows returned across all supplied inputs. |
| `maxPages` | integer | no | 10 | Maximum result pages to walk per feed (one page is about 25-50 Pins). |
| `language` | string | no | en | Pinterest UI language. It affects ranked search results and localized labels. |
| `minSaves` | integer | no |  | Keep Pins whose published save count is at least N. Pins without a published count pass through as unknown. |

11 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "keywords": [
    "minimalist kitchen"
  ],
  "pinUrls": [
    "https://www.pinterest.com/pin/142567144448888376/"
  ],
  "usernames": [
    "nasa"
  ],
  "boardUrls": [
    "https://www.pinterest.com/nasa/ceres/"
  ],
  "ideaUrls": [
    "https://www.pinterest.com/ideas/beauty/935541271955/"
  ],
  "maxItems": 25,
  "maxPages": 1,
  "mode": "searchPins"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `pinId` | Pin Id |
| `title` | Title |
| `description` | Description |
| `creator` | Creator |
| `creatorUsername` | Creator Username |
| `creatorFollowerCount` | Creator Follower Count |
| `boardName` | Board Name |
| `imageUrl` | Image Url |
| `linkUrl` | Link Url |
| `saves` | Saves |
| `createdAt` | Created At |
| `mediaType` | Media Type |
| `commentCount` | Comment Count |
| `likeCount` | Like Count |
| `reactionCount` | Reaction Count |
| `reactionCounts` | Reaction Counts |
| `detailAvailable` | Detail Available |
| `idIsEncrypted` | Id Is Encrypted |
| `sectionId` | Section Id |
| `sectionTitle` | Section Title |
| `ideaId` | Idea Id |
| `videoDurationSec` | Video Duration Sec |
| `hashtags` | Hashtags |
| `priceValue` | Price Value |
| `priceCurrency` | Price Currency |

The full dataset has 3 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/pinterest-pins-profiles-boards-and-idea-topics-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
