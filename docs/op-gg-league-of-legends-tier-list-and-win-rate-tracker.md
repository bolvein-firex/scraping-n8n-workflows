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
| `mode` | string | yes | tierList | What to fetch. OP.GG modes apply with source=opgg; OpenDota modes apply with source=opendota (legacy Dota inputs route automatically); championCatalog applies with source=riot. |
| `source` | string | no | opgg | Where to read data from. OP.GG is the default and keeps the original actor's behavior; legacy inputs that use a Dota 2 mode route to OpenDota automatically. |
| `queueType` | string | no | ranked | OP.GG queue to read (source=opgg). Classic applies to tierList and fullCounters; ARAM applies to championStats. |
| `region` | string | no | global | OP.GG server to read (source=opgg). Global combines every server OP.GG tracks. |
| `rankTier` | string | no | emerald_plus | OP.GG player rank filter (source=opgg). Champion stats mode uses the base tier for plus tiers (for example Emerald+ becomes Emerald). |
| `position` | string | no | ALL | OP.GG lane to read (source=opgg). ALL returns every lane; in fullCounters it uses each champion's primary lane. |
| `champions` | array | no |  | OP.GG champion names, keys or build URLs for mode=fullCounters (source=opgg), or champion names, keys, IDs or slugs to select and fetch full details for mode=championCatalog… |
| `heroes` | array | no |  | Dota 2 hero names, IDs or hero URLs for mode=heroMatchups (source=opendota). Example: Anti-Mage, 1, `https://www.dota2.com/hero/anti-mage.` |
| `patch` | string | no | latest | Read the latest or previous game patch for OP.GG tierList/fullCounters and Riot Data Dragon championCatalog. OP.GG Classic has no patch history and returns its current table. |
| `language` | string | no | en_US | Locale for Riot Data Dragon championCatalog records (source=riot). OP.GG and OpenDota data is English. |
| `minTier` | string | no | all | OP.GG tierList cutoff (source=opgg). OP is the strongest, then 1 through 5. Lower numbers keep stronger champions. |
| `period` | string | no | month | Time window for OP.GG champion statistics (source=opgg, mode=championStats). |

10 more optional fields on the Actor's Input tab.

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
