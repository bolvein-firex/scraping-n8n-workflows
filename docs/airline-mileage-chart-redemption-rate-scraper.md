# Airline Mileage Chart Redemption Rate Scraper: free n8n workflow

A free n8n workflow that runs the [Airline Mileage Chart Redemption Rate Scraper](https://apify.com/nimbryxo-studio/airline-mileage-chart-redemption-rate-scraper) Apify Actor and returns `issuer`, `issuerName`, `originRegion`, `destinationRegion`, `originZone` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Airline mileage chart redemption rate scraper
- Platform: Airline
- Workflow file: [workflows/airline-mileage-chart-redemption-rate-scraper.json](../workflows/airline-mileage-chart-redemption-rate-scraper.json) (import link: `https://scraperfinder.com/n8n/airline-mileage-chart-redemption-rate-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/airline-mileage-chart-redemption-rate-scraper/
- Actor: https://apify.com/nimbryxo-studio/airline-mileage-chart-redemption-rate-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/airline-mileage-chart-redemption-rate-scraper/

## Watch the Short

- [Compare airline award charts in one sheet](https://www.youtube.com/shorts/1cUBzvvUkNk)

## What it does

Read published award-chart rates from 7 loyalty programs' own PDF or HTML charts (Aeroplan, ANA, JAL, Miles & More, Qantas, KrisFlyer, Miles&Smiles), with provenance and explicit per-issuer status. No estimated taxes.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `originRegion` | string | yes | north_america | Macro region the trip departs from. Native chart zones are mapped onto these regions and are also returned in originZone/destinationZone. |
| `destinationRegion` | string | yes | europe | Macro region the trip ends in. |
| `cabin` | string | no | business | Cabin to return. Charts that do not publish a cabin are skipped for that request rather than estimated. |
| `issuers` | array | no | ["lufthansa"] | Live chart adapters: aeroplan, anaMileage, jal, lufthansa, qantas, singaporeKrisflyer, turkishMilesAndSmiles. |
| `oneWay` | boolean | no | false | Return one-way rates. Charts published as round-trip are halved and the derived field is named in derivedFields. |
| `partnerOnly` | boolean | no | false | Keep only rows for partner-operated awards. Programs whose chart is entirely partner-based return all their rows. |
| `maxResults` | integer | no | 5 | Cap on pushed mileage_chart rows. Status records do not count toward this cap. |
| `distanceMiles` | integer | no |  | Optional distance filter for distance-priced charts (Aeroplan and Qantas Classic). Zone-priced charts ignore it because their price does not depend on distance. |
| `originZone` | string | no |  | Optional case-insensitive text match on the issuer's own origin zone, e.g. "Atlantic" or "Zone 11". |
| `destinationZone` | string | no |  | Optional case-insensitive text match on the issuer's own destination zone, e.g. "North America" or "Europe". |
| `awardType` | string | no | any | Optional filter on the published award product. Choose "any" to keep every product. |
| `fallbackMode` | string | no | live_only | live_only never reuses old data. snapshot replays the most recent successful parse cached in this actor's key-value store, marked verificationStatus=static_snapshot. |

1 more optional field on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "originRegion": "north_america",
  "destinationRegion": "europe"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxResults` = 5, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `issuer` | Issuer |
| `issuerName` | Issuer Name |
| `originRegion` | Origin Region |
| `destinationRegion` | Destination Region |
| `originZone` | Origin Zone |
| `destinationZone` | Destination Zone |
| `cabin` | Cabin |
| `awardType` | Award Type |
| `miles` | Miles |
| `milesOneWay` | Miles One Way |
| `milesRoundTrip` | Miles Round Trip |
| `nativeDirection` | Native Direction |
| `isPartner` | Is Partner |
| `partnerName` | Partner Name |
| `distanceBandMin` | Distance Band Min |
| `distanceBandMax` | Distance Band Max |
| `season` | Season |
| `isPeak` | Is Peak |
| `verificationStatus` | Verification Status |
| `sourceEffectiveDate` | Source Effective Date |
| `retrievedAt` | Retrieved At |
| `parserVersion` | Parser Version |
| `contentHash` | Content Hash |
| `milesNote` | Miles Note |
| `status` | Status |
| `statusMessage` | Status Message |
| `recordsReturned` | Records Returned |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/airline-mileage-chart-redemption-rate-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
