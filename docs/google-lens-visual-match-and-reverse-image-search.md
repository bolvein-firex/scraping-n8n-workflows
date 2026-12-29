# Google Lens Visual Match and Reverse Image Search: free n8n workflow

A free n8n workflow that runs the [Google Lens Visual Match and Reverse Image Search](https://apify.com/xyrelith-data/google-lens-scraper) Apify Actor and returns `inputImageUrl`, `title`, `price`, `rating`, `reviewCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google lens visual match
- Platform: Google
- Workflow file: [workflows/google-lens-visual-match-and-reverse-image-search.json](../workflows/google-lens-visual-match-and-reverse-image-search.json) (import link: `https://scraperfinder.com/n8n/google-lens-visual-match-and-reverse-image-search.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-lens-visual-match-and-reverse-image-search/
- Actor: https://apify.com/xyrelith-data/google-lens-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-lens-visual-match-and-reverse-image-search/

## What it does

Search Google Lens with image URLs or key-value store images and get visual matches, exact matches, product offers, detected entities, related searches and OCR text with page links, thumbnails, dimensions and prices.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | all | All returns visual matches with product offers, Google's AI description and follow-up searches. Visual matches returns similar pages and images. |
| `imageUrls` | array | no |  | Public direct image URLs (JPEG, PNG, WebP, GIF, AVIF). A web page URL is not an image URL. Add one or more images in the order you want them searched. |
| `imageKeys` | array | no |  | Optional. Keys in this run's key-value store that hold image files. Use this instead of image URLs when the pictures are already in Apify storage. |
| `country` | string | no | US | Country whose Google market is used for results, prices and the shopping offers. |
| `language` | string | no | en | Interface and result language. Match coverage can differ between languages; English returns the widest coverage. |
| `maxItems` | integer | no | 100 | Maximum match rows saved for each image. One Lens lookup returns up to about 60 visual matches and up to 400 exact matches, so larger values do not create more source results. |
| `includeOcr` | boolean | no | false | Also read text from each image with Google Lens OCR. The text, language and paragraph boxes are added to the image summary. Adds about one second per image. |
| `rehostImages` | boolean | no | true | Check each full-size match image and copy images whose host blocks hotlinking into this run's key-value store, returning a public URL and keeping the source URL in… |

Starter input (edit it in **Configure input**):

```json
{
  "imageUrls": [
    "https://images.unsplash.com/photo-1502602898657-3e91760cbb34?w=640"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.12:

| Field | Label |
|---|---|
| `matchType` | Match Type |
| `inputImageUrl` | Input Image Url |
| `title` | Title |
| `source` | Source |
| `domain` | Domain |
| `pageUrl` | Page Url |
| `price` | Price |
| `currency` | Currency |
| `rating` | Rating |
| `reviewCount` | Review Count |
| `inStock` | In Stock |
| `date` | Date |
| `imageUrlOriginal` | Image Url Original |
| `thumbnailUrl` | Thumbnail Url |

The full dataset has 8 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-lens-visual-match-and-reverse-image-search.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
