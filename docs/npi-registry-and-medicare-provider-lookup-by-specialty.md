# NPI Registry & Medicare Provider Lookup by Specialty: free n8n workflow

A free n8n workflow that runs the [NPI Registry & Medicare Provider Lookup by Specialty](https://apify.com/dataspryva/national-provider-identifier-lookup-and-search) Apify Actor and returns `source`, `npi`, `firstName`, `lastName`, `practicePhone` and more as clean, deduped rows for Google Sheets or your next node.

- Job: NPI registry
- Platform: NPI
- Workflow file: [workflows/npi-registry-and-medicare-provider-lookup-by-specialty.json](../workflows/npi-registry-and-medicare-provider-lookup-by-specialty.json) (import link: `https://scraperfinder.com/n8n/npi-registry-and-medicare-provider-lookup-by-specialty.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/npi-registry-and-medicare-provider-lookup-by-specialty/
- Actor: https://apify.com/dataspryva/national-provider-identifier-lookup-and-search
- Agent skill for the same Actor: https://scraperfinder.com/skills/npi-registry-and-medicare-provider-lookup-by-specialty/

## What it does

Search US healthcare providers in the NPI Registry by name, specialty, state, city or ZIP, or batch NPIs, and add Medicare provider data: medical school, graduation year, Medicare assignment and industry payments.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchProviders | What to search. searchProviders searches by name/place/specialty; lookupByNPI resolves one or more NPIs; searchBySpecialty browses a specialty; searchByOrganization finds… |
| `source` | string | no | auto | Which public CMS dataset to search. Auto-detect uses the NPI Registry unless the input clearly targets CMS provider data or Open Payments. |
| `firstName` | string | no |  | Provider first name. Supports a trailing wildcard, e.g. Rob* (modes: searchProviders, searchBySpecialty). |
| `lastName` | string | no |  | Provider last name. Supports a trailing wildcard, e.g. Smit* (modes: searchProviders, searchBySpecialty). |
| `useFirstNameAlias` | boolean | no | false | When on, a first-name search also matches the provider's registered nickname or former first name (for example Bob for Robert). |
| `organizationName` | string | no |  | Organization or group name (NPI searchByOrganization, CMS provider facility, or Open Payments payment maker). Supports a trailing wildcard for the NPI Registry. |
| `npiNumber` | string | no |  | A 10-digit National Provider Identifier. Comma-separated values are accepted for a small batch. |
| `npiNumbers` | array | no | [] | One or more 10-digit NPIs to resolve in a single run (up to 200). Combined with npiNumber when both are supplied. |
| `specialtyDescription` | string | no |  | Taxonomy or specialty text, e.g. Internal Medicine, Cardiology or Family Practice. Used by the NPI Registry (partial matches and trailing *) and Open Payments (matches the primary… |
| `specialty` | string | no |  | Primary specialty for Medicare Doctors & Clinicians provider data (and a keyword match for Open Payments). Leave blank for any specialty. |
| `state` | string | no |  | US state or territory abbreviation to filter providers. |
| `city` | string | no |  | Filter results to providers in this city (NPI Registry and CMS provider data). |

11 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "state": "CA",
  "mode": "searchProviders"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 50, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.3:

| Field | Label |
|---|---|
| `source` | Source |
| `npi` | Npi |
| `entityType` | Entity Type |
| `firstName` | First Name |
| `lastName` | Last Name |
| `organizationName` | Organization Name |
| `primarySpecialty` | Primary Specialty |
| `specialty` | Specialty |
| `medicalSchool` | Medical School |
| `graduationYear` | Graduation Year |
| `practiceState` | Practice State |
| `practiceCity` | Practice City |
| `practicePhone` | Practice Phone |
| `acceptsMedicareAssignment` | Accepts Medicare Assignment |
| `recipientNpi` | Recipient Npi |
| `manufacturerName` | Manufacturer Name |
| `totalAmountUsd` | Total Amount Usd |
| `url` | Url |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/npi-registry-and-medicare-provider-lookup-by-specialty.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
