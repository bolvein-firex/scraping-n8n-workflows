# NHTSA VIN Decoder, Vehicle Specs & MPG Lookup: free n8n workflow

A free n8n workflow that runs the [NHTSA VIN Decoder, Vehicle Specs & MPG Lookup](https://apify.com/vexaloom-labs/nhtsa-vin-decoder-and-vehicle-model-lookup) Apify Actor and returns `make`, `model`, `modelYear`, `overallRating`, `rating` and more as clean, deduped rows for Google Sheets or your next node.

- Job: NHTSA VIN decoder, vehicle specs
- Platform: NHTSA
- Workflow file: [workflows/nhtsa-vin-decoder-vehicle-specs-and-mpg-lookup.json](../workflows/nhtsa-vin-decoder-vehicle-specs-and-mpg-lookup.json) (import link: `https://scraperfinder.com/n8n/nhtsa-vin-decoder-vehicle-specs-and-mpg-lookup.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/nhtsa-vin-decoder-vehicle-specs-and-mpg-lookup/
- Actor: https://apify.com/vexaloom-labs/nhtsa-vin-decoder-and-vehicle-model-lookup
- Agent skill for the same Actor: https://scraperfinder.com/skills/nhtsa-vin-decoder-vehicle-specs-and-mpg-lookup/

## Watch the Short

- [Match car reviews to the right model year](https://www.youtube.com/shorts/ho0CJbNfHIE)

## What it does

Decode VINs and look up NHTSA models, recalls, complaints and crash ratings plus specs, MPG, EV range, pricing, reviews and safety scores from FuelEconomy, AutoWeb, CarBuzz, Bikez, IIHS, Car and Driver, Carwow and VehiclesDB.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | decodeVIN | Choose the lookup or browse mode. NHTSA modes decode VINs, list models, recalls, complaints and crash ratings; other modes work with the source selected above. |
| `source` | string | no | nhtsa | Which site/register to use. NHTSA is the default so existing saved tasks keep working unchanged; choose All matching sources to combine every source that supports the selected… |
| `vin` | string | no |  | One VIN, or paste several separated by new lines, commas or spaces. Used by decodeVIN. |
| `vins` | array | no | [] | List of VINs for decodeVIN. Takes precedence over the single VIN field; duplicates are removed. Decoded in batches of 50. |
| `includeRecalls` | boolean | no | true | decodeVIN only: attach every NHTSA recall campaign for the decoded make, model and year, with do-not-drive flags. |
| `includeComplaints` | boolean | no | false | decodeVIN only: attach owner complaints. Popular models can have thousands; cap them with Max Complaints per Vehicle. |
| `includeSafetyRatings` | boolean | no | true | decodeVIN only: attach the closest NCAP crash-test variant with stars, rollover result and photos/videos. |
| `maxComplaintsPerVehicle` | integer | no | 50 | decodeVIN only: complaints attached per VIN, newest first. 0 keeps every complaint. The true total is always in complaintCount. |
| `includeComplaintSummaries` | boolean | no | true | decodeVIN only: keep the full complaint narrative. Turn off for much smaller rows with dates and counts only. |
| `make` | string | no |  | Vehicle make or brand, for example Toyota, Ford, Honda or harley-davidson. Used by most modes across sources. |
| `makeId` | integer | no |  | NHTSA make ID. Alternative to Make for getVehicleModels and getVehicleTypes. |
| `model` | string | no |  | Vehicle model, for example Camry, F-150 or civic. Required for recalls/complaints, CarBuzz/Car and Driver/Carwow reviews and model lookups; optional for safety ratings and some… |

25 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "getRecalls",
  "vin": "1HGCM82633A004352",
  "make": "Toyota",
  "model": "Camry",
  "modelYear": 2022,
  "manufacturer": "Toyota",
  "wmi": "1HG",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.0.2:

| Field | Label |
|---|---|
| `make` | Make |
| `model` | Model |
| `modelYear` | Model Year |
| `vin` | Vin |
| `overallRating` | Overall Rating |
| `nhtsaId` | Nhtsa Id |
| `summary` | Summary |
| `vehicleId` | Vehicle Id |
| `wmi` | Wmi |
| `odiNumber` | Odi Number |
| `manufacturerName` | Manufacturer Name |
| `bodyClass` | Body Class |
| `source` | Source |
| `url` | Url |
| `trim` | Trim |
| `mpgCombined` | Mpg Combined |
| `msrp` | Msrp |
| `horsepower` | Horsepower |
| `rating` | Rating |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/nhtsa-vin-decoder-vehicle-specs-and-mpg-lookup.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
