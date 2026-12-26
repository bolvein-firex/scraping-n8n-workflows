# AWS Open Data Registry: Datasets, S3 ARNs & Tutorials: free n8n workflow

A free n8n workflow that runs the [AWS Open Data Registry: Datasets, S3 ARNs & Tutorials](https://apify.com/crawlyth-forge/aws-open-data-registry-scraper) Apify Actor and returns `name`, `managedBy`, `updateFrequency`, `resourceCount`, `regionCount` and more as clean, deduped rows for Google Sheets or your next node.

- Job: AWS open data registry
- Platform: AWS
- Workflow file: [workflows/aws-open-data-registry-datasets-s3-arns-and-tutorials.json](../workflows/aws-open-data-registry-datasets-s3-arns-and-tutorials.json) (import link: `https://scraperfinder.com/n8n/aws-open-data-registry-datasets-s3-arns-and-tutorials.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/aws-open-data-registry-datasets-s3-arns-and-tutorials/
- Actor: https://apify.com/crawlyth-forge/aws-open-data-registry-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/aws-open-data-registry-datasets-s3-arns-and-tutorials/

## What it does

Export the Registry of Open Data on AWS as structured dataset rows with managing organization, license, tags, update cadence, S3/SNS ARNs, regions, access flags, tutorials and tools. Filter by keyword, tag, organization, license and region.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | catalog | `catalog` reads the full registry index, `resources` emits one row per S3 bucket, SNS topic or CloudFront distribution, `recent` returns the newest entries, `detail` reads… |
| `datasetIds` | array | no | [] | Registry slugs such as `1000-genomes`, registry page URLs such as `https://registry.opendata.aws/1000-genomes/`, or hosted YAML URLs. Invalid entries are skipped and reported. |
| `keyword` | string | no |  | Case-insensitive search over dataset name, description, tags, managing organization, license and ADX categories. |
| `tags` | array | no |  | Registry tags or substrings such as `climate`, `satellite imagery`, `genomics`, `aws-pds`. |
| `tagMatch` | string | no | any | Whether a dataset must carry any one requested tag or all of them. |
| `organizations` | array | no |  | Case-insensitive substrings of the managing organization, e.g. `NASA`, `NOAA`, `PhysioNet`. |
| `licenses` | array | no |  | Case-insensitive substrings of the license text or URL, e.g. `CC BY 4.0`, `Open Data Commons`, `MIT`. |
| `regions` | array | no |  | S3/SNS regions such as `us-east-1`, `us-west-2`, `eu-central-1`. A dataset matches when one of its resources is in any requested region. |
| `updateFrequency` | string | no |  | Free-text match against the published update cadence, e.g. `daily`, `monthly`, `not updated`, `as needed`. |
| `updateFrequencyCategory` | string | no |  | Normalized cadence derived from the published free-text value. |
| `resourceType` | string | no |  | Keep datasets that expose this resource type; in `resources` mode only rows of this type are emitted. |
| `requesterPaysOnly` | boolean | no | false | Keep only datasets or resources whose S3 bucket is marked Requester Pays. |

17 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "mode": "catalog",
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.2:

| Field | Label |
|---|---|
| `name` | Name |
| `managedBy` | Managed By |
| `updateFrequency` | Update Frequency |
| `resourceCount` | Resource Count |
| `regionCount` | Region Count |
| `registryEntryLastModified` | Registry Entry Last Modified |
| `deprecated` | Deprecated |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/aws-open-data-registry-datasets-s3-arns-and-tutorials.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
