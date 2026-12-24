# OP.GG LoL Tier List, Riot Champions & OpenDota Dota 2 Stats: free n8n workflow

A free n8n workflow that runs the [OP.GG LoL Tier List, Riot Champions & OpenDota Dota 2 Stats](https://apify.com/dataspryva/op-gg-league-of-legends-tier-list-and-win-rate) Apify Actor and returns `source`, `championName`, `tier`, `tierNumber`, `tierRank` and more as clean, deduped rows for Google Sheets or your next node.

- Job: OP.GG LoL tier list, riot champions
- Platform: OP.GG
- Workflow file: [workflows/op-gg-league-of-legends-tier-list-and-win-rate-tracker.json](../workflows/op-gg-league-of-legends-tier-list-and-win-rate-tracker.json) (import link: `https://scraperfinder.com/n8n/op-gg-league-of-legends-tier-list-and-win-rate-tracker.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/op-gg-league-of-legends-tier-list-and-win-rate-tracker/
- Actor: https://apify.com/dataspryva/op-gg-league-of-legends-tier-list-and-win-rate
- Agent skill for the same Actor: https://scraperfinder.com/skills/op-gg-league-of-legends-tier-list-and-win-rate-tracker/

## Watch the Short

- [See which champions moved this patch](https://www.youtube.com/shorts/8n_zHdGyO-4)

## What it does

Read OP.GG League of Legends tier lists, champion stats and counters by region, rank, lane and patch, plus Riot Data Dragon champion profiles and OpenDota Dota 2 hero stats, matches and player ranks.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | tierList | What to fetch: a champion tier list, champion statistics, or every matchup for selected champions. `byPosition` is a legacy alias for a position-scoped tier list. |
| `queueType` | string | no | ranked | Queue to read. Classic applies to tierList and fullCounters; ARAM applies to championStats. |
| `region` | string | no | global | Server to read. Global combines every server OP.GG tracks. |
| `rankTier` | string | no | emerald_plus | Only include games from this rank. Champion stats mode uses the base tier for plus tiers (e.g. Emerald+ → Emerald). |
| `position` | string | no | ALL | Lane to read. ALL returns every lane; in fullCounters it uses each champion's primary lane. |
| `champions` | array | no |  | Champion names, keys, or OP.GG build URLs to fetch every matchup for (mode=fullCounters). Example: Ahri, jinx, `https://op.gg/lol/champions/ahri/build/mid.` |
| `patch` | string | no | latest | Tier-list and fullCounter patch. OP.GG keeps the latest and previous patch; Classic has no patch history. |
| `minTier` | string | no | all | Tier-list cutoff. OP is the strongest, then 1 through 5. Lower numbers keep stronger champions. |
| `period` | string | no | month | Time window for champion statistics (mode=championStats). |
| `maxItems` | integer | no | 100 | Hard cap on emitted records. OP.GG returns at most 271 tier rows or 173 stat rows per filter. |

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 20,
  "mode": "tierList"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `source` | Source |
| `championName` | Champion Name |
| `tier` | Tier |
| `tierNumber` | Tier Number |
| `tierRank` | Tier Rank |
| `rankChange` | Rank Change |
| `winRate` | Win Rate |
| `pickRate` | Pick Rate |
| `banRate` | Ban Rate |
| `region` | Region |
| `rankTier` | Rank Tier |
| `queueType` | Queue Type |
| `patch` | Patch |

The full dataset has 51 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/op-gg-league-of-legends-tier-list-and-win-rate-tracker.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
