# Esports Prize Money, Team Rankings & Tournament Results: free n8n workflow

A free n8n workflow that runs the [Esports Prize Money, Team Rankings & Tournament Results](https://apify.com/xyrelith-data/esports-earnings-prize-money-and-tournament) Apify Actor and returns `handle`, `teamName`, `gameName`, `tournamentName`, `playerName` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Esports prize money, team rankings
- Platform: Esports
- Workflow file: [workflows/esports-prize-money-team-rankings-and-tournament-results.json](../workflows/esports-prize-money-team-rankings-and-tournament-results.json) (import link: `https://scraperfinder.com/n8n/esports-prize-money-team-rankings-and-tournament-results.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/esports-prize-money-team-rankings-and-tournament-results/
- Actor: https://apify.com/xyrelith-data/esports-earnings-prize-money-and-tournament
- Agent skill for the same Actor: https://scraperfinder.com/skills/esports-prize-money-team-rankings-and-tournament-results/

## What it does

EsportsEarnings player, team and country prize-money rankings, VLR.gg Valorant rankings/matches/events, OpenDota Dota 2 teams, players, leagues and matches, and Leaguepedia LoL tournament prize pools and placements across four cookieless sources.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | topPlayers | What data to fetch. Profile modes need the matching IDs/URLs: playerIds (playerProfile), teamIds (teamProfile), tournamentIds (tournamentProfile or lolTournamentProfile). |
| `source` | string | no | auto | Which esports site/API to read. Leave on auto to pick the source from mode (EsportsEarnings for topPlayers/topTeams/topGames/tournaments/countries and profiles, VLR.gg for… |
| `searchQuery` | string | no |  | Optional case-insensitive substring filter on the record's main names (player, team, game, tournament, league, region, event or match teams). Works across every source and mode. |
| `game` | string | no |  | EsportsEarnings game filter (topPlayers, topTeams, tournaments). Leave blank for overall/cross-game rankings and the overall tournament list. Use gameCustom for a game not listed. |
| `gameCustom` | string | no |  | Any esportsearnings.com game in `{numericId}-{slug}` form (e.g. `654-arena-of-valor`), for games not in the `game` dropdown. Overrides `game` when set. |
| `country` | string | no |  | EsportsEarnings ISO 3166-1 alpha-2 country code for topPlayersByCountry (that country's top 25 earners). Leave blank for other modes. |
| `region` | string | no | world | Region for VLR.gg rankings (source=vlrgg, mode=rankings). Legacy value `latin-america` is accepted and mapped to LA-N in code. |
| `year` | integer | no |  | Calendar year for EsportsEarnings list rankings (topPlayers, topTeams, topGames, topCountries, tournaments) and for Leaguepedia lolTournaments. |
| `month` | integer | no |  | Optional month (1-12) for mode=topPlayers when `year` is set. Returns that month's player earnings ranking. |
| `playerIds` | array | no |  | One or more players. Each entry can be a numeric player ID (e.g. 3304), an id-slug (e.g. 3304-n0tail-johan-sundstein), an esportsearnings.com player path, or a full URL. |
| `teamIds` | array | no |  | One or more teams. Each entry can be a numeric team ID (e.g. 102), an id-slug (e.g. 102-team-liquid), an esportsearnings.com team path, or a full URL. |
| `tournamentIds` | array | no |  | One or more tournaments. For EsportsEarnings tournamentProfile: numeric tournament ID, id-slug, path or full esportsearnings.com URL. |

1 more optional field on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "country": "us",
  "maxItems": 25,
  "mode": "topPlayers",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `handle` | Handle |
| `teamName` | Team Name |
| `gameName` | Game Name |
| `tournamentName` | Tournament Name |
| `country` | Country |
| `game` | Game |
| `totalEarningsUsd` | Total Earnings Usd |
| `totalPrizeMoneyUsd` | Total Prize Money Usd |
| `prizePoolUsd` | Prize Pool Usd |
| `tournamentCount` | Tournament Count |
| `source` | Source |
| `league` | League |
| `leagueName` | League Name |
| `playerName` | Player Name |
| `eventName` | Event Name |
| `region` | Region |
| `prizePool` | Prize Pool |
| `totalPrizeUsd` | Total Prize Usd |
| `team1` | Team1 |
| `team2` | Team2 |
| `matchTime` | Match Time |
| `startTime` | Start Time |
| `status` | Status |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/esports-prize-money-team-rankings-and-tournament-results.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
