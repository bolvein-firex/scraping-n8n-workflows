# YouTube Channel Contact Email Finder: free n8n workflow

A free n8n workflow that runs the [YouTube Channel Contact Email Finder](https://apify.com/nimbryxo-studio/youtube-channel-contact-email-finder) Apify Actor and returns `handle`, `name`, `url`, `primaryEmail`, `emails` and more as clean, deduped rows for Google Sheets or your next node.

- Job: YouTube channel email finder
- Platform: YouTube
- Workflow file: [workflows/youtube-channel-contact-email-finder.json](../workflows/youtube-channel-contact-email-finder.json) (import link: `https://scraperfinder.com/n8n/youtube-channel-contact-email-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/youtube-channel-contact-email-finder/
- Actor: https://apify.com/nimbryxo-studio/youtube-channel-contact-email-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/youtube-channel-contact-email-finder/

## Watch the Short

- [Find the creator emails your search missed](https://www.youtube.com/shorts/3zo7idHTMJA)

## What it does

Find publicly listed contact emails for YouTube channels by scanning About pages, linked websites, recent video descriptions, and link hubs. Supports channel URLs, @handles, channel IDs, video URLs, and keyword search. No login or API key needed.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | channels | Choose whether to scrape the channels you provide or discover channels from search queries. |
| `channels` | array | no |  | YouTube channel URLs, @handles, UC... channel IDs, or video URLs (mode=channels). Video URLs resolve to their channel. |
| `searchQueries` | array | no |  | Keywords used to discover channels through YouTube search (mode=search). Each query returns up to about 20 channels; duplicates and maxChannels are applied across queries. |
| `maxChannels` | integer | no | 100 | Maximum number of unique channels processed per run, across both modes. |
| `includeWebsite` | boolean | no | true | Visit up to two linked websites (home, contact/about pages and common paths) and one link-in-bio hub per channel. |
| `includeVideoDescriptions` | boolean | no | true | Read the descriptions of the latest five videos on each channel. |
| `onlyWithEmail` | boolean | no | false | When enabled, channels with no public email are left out of the dataset. Error records are still reported. |
| `emailDomains` | array | no |  | Optional list of domains to keep, for example brand.com or gmail.com. Leave empty to keep every discovered email. |
| `maxEmailsPerChannel` | integer | no | 5 | Upper bound on the emails returned for each channel. The highest-value public contact is chosen as primaryEmail. |
| `proxyConfiguration` | object | no |  | Optional. The actor works without a proxy; set this only when your runs need a specific Apify Proxy connection. |

Starter input (edit it in **Configure input**):

```json
{
  "channels": [
    "@mkbhd",
    "@LinusTechTips"
  ],
  "maxChannels": 2,
  "searchQueries": [
    "gaming setup",
    "mechanical keyboard"
  ],
  "mode": "channels"
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 2.0.1:

| Field | Label |
|---|---|
| `channelId` | Channel ID |
| `handle` | Handle |
| `name` | Channel name |
| `url` | Channel URL |
| `subscriberCount` | Subscribers |
| `country` | Country |
| `primaryEmail` | Primary email |
| `emailSource` | Email source |
| `emails` | All emails |
| `hasHiddenEmail` | Hidden email gate |
| `websiteCandidate` | Website |
| `links` | Links |
| `socials` | Socials |

The full dataset has 3 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/youtube-channel-contact-email-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
