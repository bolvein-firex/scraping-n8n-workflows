# Google Maps Photo Gallery Extractor by Category: free n8n workflow

A free n8n workflow that runs the [Google Maps Photo Gallery Extractor by Category](https://apify.com/nimbryxo-studio/google-maps-photo-gallery-extractor-by-category) Apify Actor and returns `photoIndex`, `photoUrl`, `thumbnailUrl`, `businessName`, `isStreetView` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Google Maps photo gallery scraper
- Platform: Google Maps
- Workflow file: [workflows/google-maps-photo-gallery-extractor-by-category.json](../workflows/google-maps-photo-gallery-extractor-by-category.json) (import link: `https://scraperfinder.com/n8n/google-maps-photo-gallery-extractor-by-category.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/google-maps-photo-gallery-extractor-by-category/
- Actor: https://apify.com/nimbryxo-studio/google-maps-photo-gallery-extractor-by-category
- Agent skill for the same Actor: https://scraperfinder.com/skills/google-maps-photo-gallery-extractor-by-category/

## Watch the Short

- [Your restaurant photo audit in one sheet](https://www.youtube.com/shorts/Ui4kwP3ShdA)

## What it does

Collect public photos and videos from Google Maps places by URL, Place ID, feature ID, CID or search query. Each row carries the image and video links, dimensions, contributor, upload date, owner/visitor flag and place context.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | place | Choose whether to read photos for specific places or to search for places first. |
| `placeUrls` | array | no | [] | Google Maps place links, share links, Place IDs (ChIJ...), feature IDs (0x...:0x...), numeric CIDs, or business names. Used when mode is place. |
| `searchQueries` | array | no | [] | Places to find, for example "coffee shops in New York". Include a city or area for precise matches. Used when mode is search. |
| `maxPlacesPerQuery` | integer | no | 20 | Maximum number of places to take from each search query (1-100). |
| `maxPhotos` | integer | no | 100 | Maximum number of photos and videos to return for each place (1-10000). The actor stops earlier when Google's public sample ends. |
| `photoCategory` | string | no | all | Choose which media to return. Owner and visitor filters read each photo's public contributor and only return media whose owner/visitor status is known. |
| `enrichDetails` | boolean | no | true | Read the contributor name and profile, exact upload date, caption, video download link and video length when Google publishes them. |
| `language` | string | no | en | Language for place names, categories and dates. |
| `imageSize` | string | no | original | Resolution for the main photo URL. Thumbnail is about 200 px, medium about 800 px, large about 1600 px, original is the largest Google serves. |
| `minWidth` | integer | no | 0 | Drop media narrower than this. Set to 0 to keep every width. |
| `minHeight` | integer | no | 0 | Drop media shorter than this. Set to 0 to keep every height. |

Starter input (edit it in **Configure input**):

```json
{
  "placeUrls": [
    "https://www.google.com/maps/place/Empire+State+Building/@40.7484405,-73.9878584,17z/data=!3m1!4b1!4m6!3m5!1s0x89c259a9b3117469:0xd134e199a405a163!8m2!3d40.7484405!4d-73.9878584!16zL20vMDJfMjg2"
  ],
  "maxPlacesPerQuery": 25,
  "maxPhotos": 1,
  "enrichDetails": false,
  "mode": "place"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPlacesPerQuery` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `photoId` | Photo ID |
| `photoIndex` | Position |
| `photoUrl` | Photo URL |
| `thumbnailUrl` | Thumbnail |
| `businessName` | Place |
| `placeId` | Place ID |
| `featureId` | Feature ID |
| `placeUrl` | Place Url |
| `category` | Category |
| `mediaType` | Media |
| `isVideo` | Video |
| `isStreetView` | Street View |
| `photosComplete` | Complete |
| `stopReason` | Stop reason |
| `advertisedCount` | Advertised count |
| `placePhotoIndex` | Source position |
| `collectedCount` | Collected |
| `contributorName` | Contributor |
| `contributorUrl` | Contributor URL |
| `contributorId` | Contributor ID |
| `contributorAvatarUrl` | Contributor Avatar Url |
| `isOwnerPhoto` | Owner photo |
| `uploadDate` | Uploaded |
| `uploadDateOriginal` | Uploaded (display) |
| `width` | Width |
| `height` | Height |
| `aspectRatio` | Aspect Ratio |
| `orientation` | Orientation |
| `latitude` | Latitude |
| `longitude` | Longitude |
| `videoUrl` | Video URL |
| `videoDuration` | Video length |
| `videoDurationSeconds` | Video Duration Seconds |
| `caption` | Caption |
| `tags` | Tags |
| `placeCategory` | Place category |
| `placeCategories` | Place Categories |
| `placeAddress` | Place Address |

The full dataset has 4 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `placeId` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/google-maps-photo-gallery-extractor-by-category.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
