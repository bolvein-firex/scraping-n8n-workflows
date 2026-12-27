# MLB Stats, Statcast & FanGraphs Leaderboard Scraper: free n8n workflow

A free n8n workflow that runs the [MLB Stats, Statcast & FanGraphs Leaderboard Scraper](https://apify.com/dataspryva/official-mlb-team-schedule-and-stat-line-scraper) Apify Actor and returns `source`, `playerName`, `teamName`, `gamePk`, `officialDate` and more as clean, deduped rows for Google Sheets or your next node.

- Job: MLB stats, statcast scraper
- Platform: MLB
- Workflow file: [workflows/official-mlb-team-schedule-and-stat-line-scraper.json](../workflows/official-mlb-team-schedule-and-stat-line-scraper.json) (import link: `https://scraperfinder.com/n8n/official-mlb-team-schedule-and-stat-line-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/official-mlb-team-schedule-and-stat-line-scraper/
- Actor: https://apify.com/dataspryva/official-mlb-team-schedule-and-stat-line-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/official-mlb-team-schedule-and-stat-line-scraper/

## Watch the Short

- [Stop copying baseball game logs by hand](https://www.youtube.com/shorts/srC1eEWh3HA)

## What it does

Get MLB hitting, pitching and fielding lines, rosters, schedules and standings, plus Baseball Savant Statcast expected stats, sprint speed and percentile ranks, and FanGraphs leaderboards with WAR and advanced metrics by season.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | getPlayerStats | What to fetch. Modes belong to the selected source (or are auto-routed by mode): MLB Stats API has nine modes for teams, players/rosters, player stats, game logs, schedules… |
| `source` | string | no | mlb | Which data source to query. Defaults to MLB's official Stats API. |
| `seasons` | array | no | [] | Season years, e.g. 2024 or 2025. Leave empty for the current season. Stats cover 1876 onward; schedules cover 1901 onward; Baseball Savant covers 2015 onward; FanGraphs covers… |
| `teamIds` | array | no | [] | Filter by MLB team IDs (147 = Yankees), team names (Yankees), abbreviations (NYY), or team URLs (`https://www.mlb.com/yankees`). Leave empty for all teams. |
| `playerIds` | array | no | [] | MLB player IDs, e.g. 660271 for Shohei Ohtani. Used by MLB players, player stats and game log modes. Use Search query to find a player ID by name. |
| `gamePks` | array | no | [] | MLB game IDs (gamePk), e.g. 822974, used by mode=getBoxscore. Leave empty to derive games from seasons, dates or teams. |
| `startDate` | string | no |  | Start date in YYYY-MM-DD format. Used by schedule, box score, and player stats (statType=byDateRange). A single date can be set in either date field. |
| `endDate` | string | no |  | End date in YYYY-MM-DD format. Used by schedule, box score, and player stats (statType=byDateRange). |
| `statGroup` | string | no | hitting | Which stat category to return for players, player stats, game logs, box scores, and leaders. |
| `statType` | string | no | season | Scope for mode=getPlayerStats. Season, career and date-range stats work for the whole player pool; season-by-season, month, day-of-week and home-and-away splits require playerIds… |
| `playerSide` | string | no | batter | Batter or pitcher leaderboard for Baseball Savant modes (xStats, percentileRankings, statcast). |
| `rosterType` | string | no | active | Which roster to return for mode=getPlayers when teamIds is set. |

10 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "getPlayers",
  "maxItems": 25,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.2.1:

| Field | Label |
|---|---|
| `source` | Source |
| `playerName` | Player Name |
| `teamName` | Team Name |
| `gamePk` | Game Pk |
| `officialDate` | Official Date |
| `mode` | Mode |
| `war` | War |
| `xBA` | X BA |
| `xwOBA` | Xw OBA |
| `homeRuns` | Home Runs |
| `era` | Era |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/official-mlb-team-schedule-and-stat-line-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
