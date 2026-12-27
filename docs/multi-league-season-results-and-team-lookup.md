# Multi-League Sports Results, Rankings & Odds Lookup: free n8n workflow

A free n8n workflow that runs the [Multi-League Sports Results, Rankings & Odds Lookup](https://apify.com/dataspryva/multi-league-season-results-and-team-lookup) Apify Actor and returns `source`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Multi-League sports results, rankings
- Platform: Multi-League
- Workflow file: [workflows/multi-league-season-results-and-team-lookup.json](../workflows/multi-league-season-results-and-team-lookup.json) (import link: `https://scraperfinder.com/n8n/multi-league-season-results-and-team-lookup.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/multi-league-season-results-and-team-lookup/
- Actor: https://apify.com/dataspryva/multi-league-season-results-and-team-lookup
- Agent skill for the same Actor: https://scraperfinder.com/skills/multi-league-season-results-and-team-lookup/

## Watch the Short

- [Build the season sheet from match scores](https://www.youtube.com/shorts/-_kZpsDWfXw)

## What it does

Get season results with bookmaker odds across 30+ leagues on OddsPortal, plus results, rankings and athlete profiles from AFL, biathlon, badminton, cycling, skiing, athletics, horse racing, climbing, judo, aquatics, surfing, snooker, Formula 1 and ESPN leagues.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | results | Mode of the selected source. The original OddsPortal modes are results, teams and teamSearch; other modes belong to their source. |
| `source` | string | no | oddsportal | Which site or API to fetch. Keep OddsPortal for the original behaviour, or pick a sport source. auto reads the host from leagueUrls/startUrls. |
| `sport` | string | no | epl | Competition for OddsPortal, Football-Data and ESPN sources. For other sources it is ignored. Ignored when leagueUrls is set. |
| `season` | string | no | 2024-2025 | Season to fetch. Soccer leagues use YYYY-YYYY (a single year like 2024 expands to 2023-2025-style ranges automatically where supported), calendar leagues use YYYY; 'current'… |
| `division` | string | no |  | Football-Data.co.uk CSV division code for source=footballdata. Overrides League if set. |
| `searchQuery` | string | no |  | Name, keyword or place to search for in the selected source. Maps to each source's own search field (BWF searchName, HRN horseName, FIS lastname, OddsPortal teamQuery fallback… |
| `teamQuery` | string | no |  | Team to look up by name in OddsPortal teamSearch mode, e.g. Arsenal or Real Madrid. |
| `leagueUrls` | array | no | [] | Optional: one or more OddsPortal league or season-results URLs. Overrides League and Season for OddsPortal, and can auto-detect the source. |
| `startUrls` | array | no | [] | Optional: one or more source profile or event URLs (e.g. BWF player profile URLs for source=bwf mode=byUrl). Also used by source=auto. |
| `maxItems` | integer | no | 20 | Maximum records to return (1-10000). The run also stops when the source runs out of pages. |
| `includeOdds` | boolean | no | true | Add bookmaker odds to each result (OddsPortal average/max/per-bookmaker prices; Football-Data bookmaker + average/max columns). |
| `includeUpcoming` | boolean | no | true | Keep scheduled and in-progress OddsPortal matches; turn off to get only finished results. |

72 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "teamQuery": "Arsenal",
  "enrichTeams": false,
  "mode": "results",
  "keyword": "coffee shop",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.1.1:

| Field | Label |
|---|---|
| `source` | Source |
| `homeTeam` | Home Team |
| `awayTeam` | Away Team |
| `homeScore` | Home Score |
| `awayScore` | Away Score |
| `matchDate` | Match Date |
| `status` | Status |
| `oddsHome` | Odds Home |
| `oddsDraw` | Odds Draw |
| `oddsAway` | Odds Away |
| `bookmakerCount` | Bookmaker Count |

The full dataset has 24 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/multi-league-season-results-and-team-lookup.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
