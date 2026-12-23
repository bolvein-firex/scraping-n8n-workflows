# NCAA Stats & Scores: Leaderboards, Polls & Standings: free n8n workflow

A free n8n workflow that runs the [NCAA Stats & Scores: Leaderboards, Polls & Standings](https://apify.com/nimbryxo-studio/ncaa-team-and-player-leaderboards-polls) Apify Actor and returns `value`, `title`, `rank`, `playerName`, `hasBoxscore` and more as clean, deduped rows for Google Sheets or your next node.

- Job: NCAA stats
- Platform: NCAA
- Workflow file: [workflows/ncaa-stats-and-scores-leaderboards-polls-and-standings.json](../workflows/ncaa-stats-and-scores-leaderboards-polls-and-standings.json) (import link: `https://scraperfinder.com/n8n/ncaa-stats-and-scores-leaderboards-polls-and-standings.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/ncaa-stats-and-scores-leaderboards-polls-and-standings/
- Actor: https://apify.com/nimbryxo-studio/ncaa-team-and-player-leaderboards-polls
- Agent skill for the same Actor: https://scraperfinder.com/skills/ncaa-stats-and-scores-leaderboards-polls-and-standings/

## Watch the Short

- [Your bracket report can skip forty tabs](https://www.youtube.com/shorts/vvaGMFD_zL0)

## What it does

NCAA stats and scores: team and player leaderboards, polls, standings, school directory, schedules, team seasons, brackets, game details and championship history for 14 sports across Divisions I-III.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | teamStats | What to scrape from NCAA.com. `listOptions` returns the valid modes, sports, divisions, categories, polls, and conferences from the built-in catalog (optionally scoped with… |
| `sport` | string | no | basketball-men | NCAA sport to scrape. Required for the sport-specific modes; ignored by `mode=teams` and `mode=gameDetail`; optional scope for `mode=listOptions`. |
| `division` | string | no | d1 | NCAA competition division. Football uses FBS/FCS; men's volleyball and women's ice hockey use `nc` (National Collegiate) for polls and history. |
| `statCategory` | string | no | Scoring Offense | (mode=teamStats or individualStats) The statistic to rank by. Every NCAA.com category is listed; the valid set depends on the chosen sport and mode. |
| `season` | string | no | current | (mode=teamStats, individualStats, teamSchedule, or brackets) Season/year. `Current season` follows whichever season NCAA.com is actively showing. |
| `pollSlug` | string | no | di-mens-basketball-associated-press | (mode=rankings) Which NCAA-hosted poll to scrape. The valid set depends on the chosen sport and division. |
| `gameIds` | array | no | [] | (mode=gameDetail) NCAA game IDs or game-page URLs, e.g. `6649632` or `https://www.ncaa.com/game/6649632`. |
| `team` | string | no |  | Optional case-insensitive team/school name or NCAA.com school slug filter. Applies to leaderboards, polls, standings, schedules, teamSchedule, brackets, game detail, and the… |
| `playerName` | string | no |  | (mode=individualStats) Optional case-insensitive player-name filter, e.g. `Dybantsa`. Searches the rows of the selected player leaderboard. |
| `conference` | string | no | all | (mode=standings or schedules) Optional conference filter. Standings are fetched from the chosen conference's own page; schedules keep games involving a team from that conference. |
| `rankFrom` | integer | no |  | Optional lowest rank to keep (inclusive) for leaderboards and polls. Records without a published rank are excluded. |
| `rankTo` | integer | no |  | Optional highest rank to keep (inclusive) for leaderboards and polls. Records without a published rank are excluded. |

9 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "includeBoxscore": false,
  "maxItems": 25,
  "mode": "teamStats"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.2.1:

| Field | Label |
|---|---|
| `optionType` | Option Type |
| `value` | Value |
| `title` | Title |
| `rank` | Rank |
| `team` | Team |
| `playerName` | Player Name |
| `school` | School |
| `conference` | Conference |
| `statCategory` | Stat Category |
| `statValue` | Stat Value |
| `statLabel` | Stat Label |
| `season` | Season |
| `seasonLabel` | Season Label |
| `seasonYear` | Season Year |
| `date` | Date |
| `homeTeam` | Home Team |
| `awayTeam` | Away Team |
| `pollSlug` | Poll Slug |
| `requestedPoll` | Requested Poll |
| `usedPoll` | Used Poll |
| `fallbackUsed` | Fallback Used |
| `year` | Year |
| `champion` | Champion |
| `championshipId` | Championship Id |
| `championshipTitle` | Championship Title |
| `championshipYear` | Championship Year |
| `roundNumber` | Round Number |
| `roundTitle` | Round Title |
| `region` | Region |
| `homeSeed` | Home Seed |
| `awaySeed` | Away Seed |
| `bracketUrl` | Bracket Url |
| `gameId` | Game Id |
| `venue` | Venue |
| `hasBoxscore` | Has Boxscore |
| `hasPbp` | Has Pbp |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/ncaa-stats-and-scores-leaderboards-polls-and-standings.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
