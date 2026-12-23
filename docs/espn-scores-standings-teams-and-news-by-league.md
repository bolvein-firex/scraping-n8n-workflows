# ESPN Scores & Stats plus F1, NASCAR, IndyCar and Cricket: free n8n workflow

A free n8n workflow that runs the [ESPN Scores & Stats plus F1, NASCAR, IndyCar and Cricket](https://apify.com/vexaloom-labs/espn-scores-standings-teams-and-news-by-league) Apify Actor and returns `source`, `mode`, `sport`, `homeScore`, `awayScore` and more as clean, deduped rows for Google Sheets or your next node.

- Job: ESPN scores
- Platform: ESPN
- Workflow file: [workflows/espn-scores-standings-teams-and-news-by-league.json](../workflows/espn-scores-standings-teams-and-news-by-league.json) (import link: `https://scraperfinder.com/n8n/espn-scores-standings-teams-and-news-by-league.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/espn-scores-standings-teams-and-news-by-league/
- Actor: https://apify.com/vexaloom-labs/espn-scores-standings-teams-and-news-by-league
- Agent skill for the same Actor: https://scraperfinder.com/skills/espn-scores-standings-teams-and-news-by-league/

## Watch the Short

- [The NBA slate, ready before tipoff](https://www.youtube.com/shorts/3l0-w6FeFis)

## What it does

Scrape ESPN scores, standings, rosters, player stats, schedules, news and odds across 36 leagues, plus Formula 1, NASCAR and IndyCar results and standings, Cricsheet cricket match data and StatMuse natural-language stat answers.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | news | What to fetch. Racing and cricket sources share the intent modes results, qualifying, stats and currentRace. |
| `source` | string | no | auto | Which sports data source to use. 'auto' detects pasted URLs and otherwise keeps the original ESPN modes on ESPN. |
| `league` | string | no | nba | League, series or competition slug. ESPN leagues derive their sport automatically; source-specific leagues include NASCAR, IndyCar, OpenLigaDB and StatMuse leagues. |
| `leagues` | array | no |  | Optional multi-league override for modes that iterate leagues (scoreboard, odds, standings, teams, teamDetail, news, players, schedule, rankings), e.g. ["nba","nfl"]. |
| `urls` | array | no |  | Optional URLs to auto-detect source and entity, e.g. a formula1.com race URL or a StatMuse ask URL. Fills raceSlug/season/query/league when those fields are empty. |
| `datePreset` | string | no | today | Date window for scoreboard and odds. ESPN accepts one date per request, so ranges are fetched one day at a time. |
| `startDate` | string | no |  | First date for datePreset=custom, in YYYYMMDD or YYYY-MM-DD. Also used as a date filter for ESPN, OpenLigaDB and NHL inputs where applicable. |
| `endDate` | string | no |  | Last date for datePreset=custom (inclusive), in YYYYMMDD or YYYY-MM-DD. Maximum 366 days. Also used as a date filter for ESPN, OpenLigaDB and NHL inputs where applicable. |
| `season` | integer | no |  | Season year for standings, schedules, racing, OpenLigaDB and Cricsheet archives (e.g. 2025). Leave blank for the current season/default. |
| `seasonType` | string | no |  | Filter a team schedule by season phase (ignored for soccer schedules, which ESPN reports as one league season). |
| `matchType` | string | no |  | Cricket format for source=cricsheet. Leave blank for the latest Cricsheet archive. |
| `statType` | string | no | batting | Which cricket view to return for source=cricsheet mode=stats: batting innings, bowling innings or match results. |

22 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "includeTeamDetails": false,
  "maxItems": 25,
  "mode": "news"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.2:

| Field | Label |
|---|---|
| `source` | Source |
| `mode` | Mode |
| `sport` | Sport |
| `league` | League |
| `name` | Name |
| `status` | Status |
| `homeTeam` | Home Team |
| `awayTeam` | Away Team |
| `homeScore` | Home Score |
| `awayScore` | Away Score |
| `date` | Date |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/espn-scores-standings-teams-and-news-by-league.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
