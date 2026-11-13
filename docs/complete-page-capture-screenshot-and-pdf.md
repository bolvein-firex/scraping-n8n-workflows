# Complete Page Capture - Screenshot & PDF: free n8n workflow

A free n8n workflow that runs the [Complete Page Capture - Screenshot & PDF](https://apify.com/nimbryxo-studio/full-page-website-screenshot-and-pdf-capture) Apify Actor and returns `startUrl`, `url`, `pageTitle`, `status`, `httpStatus` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Complete page capture
- Platform: Complete
- Workflow file: [workflows/complete-page-capture-screenshot-and-pdf.json](../workflows/complete-page-capture-screenshot-and-pdf.json) (raw: `https://raw.githubusercontent.com/bolvein-firex/scraping-n8n-workflows/main/workflows/complete-page-capture-screenshot-and-pdf.json`)
- Actor: https://apify.com/nimbryxo-studio/full-page-website-screenshot-and-pdf-capture
- Agent skill for the same Actor: https://github.com/bolvein-firex/scraping-skills/blob/main/skills/complete-page-capture-screenshot-and-pdf/SKILL.md

## What it does

Capture complete full-page screenshots or PDFs of any URL list. Scrolls lazy content, waits for images and fonts, removes fixed headers and consent overlays, emulates real devices, and reports blocks and truncation instead of returning a broken image.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `urls` | array | yes |  | Web pages to capture. Each item can be a URL object or a plain URL string. Bare domains such as example.com are accepted and use https. |
| `format` | string | no | png | PNG is lossless, JPEG and WebP are smaller, PDF produces a printable document. WebP conversion uses Pillow after the browser capture. |
| `quality` | integer | no | 85 | Quality for JPEG and WebP output (1-100). Ignored for PNG and PDF. |
| `fullPage` | boolean | no | true | Capture the full scrollable page. Turn off to capture only the visible viewport. A selector overrides this option. |
| `selector` | string | no |  | Optional CSS selector. When set, captures only that element and ignores fullPage. Example: main, #pricing, article. |
| `device` | string | no | custom | Device preset. Custom uses the viewport width, height and scale factor below. Presets emulate a real mobile or desktop browser. |
| `viewportWidth` | integer | no | 1280 | Browser viewport width in pixels when Device is Custom. |
| `viewportHeight` | integer | no | 1080 | Browser viewport height in pixels when Device is Custom. |
| `deviceScaleFactor` | integer | no | 1 | Pixel density for Device=Custom: 1 is standard, 2 is retina, 3 is high-DPI mobile. Device presets use their own scale factor. |
| `colorScheme` | string | no | no-preference | Request the site's light or dark theme through prefers-color-scheme where the site supports it. |
| `locale` | string | no | en-US | Locale used for navigator.language and localized pages. |
| `waitUntil` | string | no | load | Navigation readiness. DOM content loaded is the fastest reliable default; network idle can stall on analytics-heavy sites. |

23 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "urls": [
    {
      "url": "https://www.apify.com/"
    }
  ],
  "waitUntil": "domcontentloaded",
  "waitForImages": false,
  "scrollToBottom": false,
  "delayAfterScrolling": 0,
  "waitUntilNetworkIdleAfterScrollTimeout": 1000,
  "maxRetries": 0
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `startUrl` | Input URL |
| `url` | Final URL |
| `pageTitle` | Page title |
| `status` | Status |
| `httpStatus` | HTTP |
| `blocked` | Blocked |
| `format` | Format |
| `imageWidth` | Width |
| `imageHeight` | Height |
| `fileSizeBytes` | Bytes |
| `screenshotUrl` | Screenshot |
| `timestamp` | Timestamp |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://raw.githubusercontent.com/bolvein-firex/scraping-n8n-workflows/main/workflows/complete-page-capture-screenshot-and-pdf.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
