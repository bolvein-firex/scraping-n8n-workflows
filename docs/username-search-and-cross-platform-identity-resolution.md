# Username Search & Cross-Platform Identity Resolution: free n8n workflow

A free n8n workflow that runs the [Username Search & Cross-Platform Identity Resolution](https://apify.com/nimbryxo-studio/username-search-and-cross-platform-identity) Apify Actor and returns `username`, `foundCount`, `verifiedCount`, `checkedCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Username search
- Platform: Username
- Workflow file: [workflows/username-search-and-cross-platform-identity-resolution.json](../workflows/username-search-and-cross-platform-identity-resolution.json) (import link: `https://scraperfinder.com/n8n/username-search-and-cross-platform-identity-resolution.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/username-search-and-cross-platform-identity-resolution/
- Actor: https://apify.com/nimbryxo-studio/username-search-and-cross-platform-identity
- Agent skill for the same Actor: https://scraperfinder.com/skills/username-search-and-cross-platform-identity-resolution/

## Watch the Short

- [Find company handles and review their matches](https://www.youtube.com/shorts/5BiPc08D-UE)

## What it does

Search usernames across 400+ social networks with target-network filtering and per-site statuses, verify found profiles, optionally extract public profile details, then confirm which account on a specific platform truly belongs to a known profile using transparent, signal-based confidence scoring.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | broadSearch | broadSearch: check usernames across networks (optionally filtered) and return every found profile with its status. |
| `usernames` | array | no |  | Usernames to search for (mode=broadSearch). Accepts one to 500, but only maxUsernames (default 100) are processed per run; the status message and record warnings report any… |
| `targetNetworks` | array | no |  | Limit the search/resolution to these networks. Omit to check the 410-site safe sweep (435 vendored sites minus 17 adult/NSFW and 8 known-false-positive sites; Reddit is only… |
| `includeNsfw` | boolean | no | false | When no targetNetworks are supplied, also check the 17 adult/NSFW sites in the site database. Off by default. |
| `includeUnreliable` | boolean | no | false | When no targetNetworks are supplied, also check the 8 sites that reported random control handles as found in live testing. Their results are marked unreliable. Off by default. |
| `verifyResults` | boolean | no | true | Re-open each found profile page. broadSearch drops dead URLs and keeps gated pages flagged; identityResolution marks every candidate with profileExists/verificationStatus and only… |
| `extractProfileFields` | boolean | no | false | Opt in to public profile details (display name, bio, avatar, location, follower count where the source exposes them) in both modes. |
| `maxUsernames` | integer | no | 100 | How many usernames a broadSearch run will process. Defaults to 100; raise it to 500 for larger batches. |
| `maxConcurrency` | integer | no | 2 | How many usernames are searched at the same time in broadSearch. Lower this on a small-memory run. |
| `requestTimeoutSecs` | integer | no | 20 | Per-site timeout for existence checks and profile verification. |
| `sourceProfile` | object | no |  | The known account to resolve against (mode=identityResolution). Example: {"platform": "github", "handle": "torvalds"}. The legacy `profile` key is still accepted. |
| `sourceOverrides` | object | no |  | Optional manual displayName/bio/avatarUrl for the source profile, used when the source platform cannot be read or to supplement missing data. |

4 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "usernames": [
    "torvalds"
  ],
  "targetNetworks": [
    "GitHub"
  ],
  "maxUsernames": 1,
  "maxConcurrency": 1,
  "requestTimeoutSecs": 15,
  "sourceProfile": {
    "platform": "github",
    "handle": "torvalds"
  },
  "mode": "broadSearch"
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `username` | Username |
| `foundCount` | Found Count |
| `verifiedCount` | Verified Count |
| `checkedCount` | Checked Count |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/username-search-and-cross-platform-identity-resolution.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
