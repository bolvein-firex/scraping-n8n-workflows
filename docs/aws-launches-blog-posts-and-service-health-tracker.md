# AWS Launches, Blog Posts & Service Health Tracker: free n8n workflow

A free n8n workflow that runs the [AWS Launches, Blog Posts & Service Health Tracker](https://apify.com/crawlyth-forge/aws-launches-health-scraper) Apify Actor and returns `headline`, `title`, `service`, `region`, `status` and more as clean, deduped rows for Google Sheets or your next node.

- Job: AWS launches, blog posts
- Platform: AWS
- Workflow file: [workflows/aws-launches-blog-posts-and-service-health-tracker.json](../workflows/aws-launches-blog-posts-and-service-health-tracker.json) (import link: `https://scraperfinder.com/n8n/aws-launches-blog-posts-and-service-health-tracker.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/aws-launches-blog-posts-and-service-health-tracker/
- Actor: https://apify.com/crawlyth-forge/aws-launches-health-scraper
- Agent skill for the same Actor: https://scraperfinder.com/skills/aws-launches-blog-posts-and-service-health-tracker/

## What it does

Track AWS What's New launches, blog posts, public service health and new-item alerts. Filter by service, category, region, keyword or date; monitor mode persists state and emits only new items.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | whatsNew | What to collect. |
| `maxItems` | integer | no | 50 | Maximum records to emit in this run. |
| `locale` | string | no | en_US | Content locale for What's New and blog directory requests. (mode=whatsNew, mode=blogs) |
| `dateFrom` | string | no |  | Only items published on or after this date (YYYY-MM-DD or ISO 8601). |
| `dateTo` | string | no |  | Only items published on or before this date (YYYY-MM-DD or ISO 8601). |
| `keywords` | array | no | [] | Search terms. Multiple keywords are searched separately and results are merged. (mode=whatsNew, mode=blogs, mode=monitor) |
| `whatsNewServices` | array | no | [] | What's New service tags, e.g. amazon-ec2, aws-lambda, amazon-s3, amazon-bedrock, or short names like ec2 or lambda. Multiple services are merged. (mode=whatsNew) |
| `whatsNewCategories` | array | no | [] | Category slugs or names, e.g. compute, analytics, artificial-intelligence, security-identity-and-compliance, storage. (mode=whatsNew) |
| `whatsNewRegions` | array | no | [] | Region codes or names mentioned in an announcement, e.g. us-east-1, eu-west-1, Tokyo, N. Virginia. (mode=whatsNew) |
| `includeBodyText` | boolean | no | true | Add the plain-text announcement body to each What's New record. (mode=whatsNew) |
| `blogs` | array | no | [] | AWS blog slugs or URLs, e.g. aws, compute, machine-learning, security, architecture, big-data, database, devops, storage, containers. (mode=blogs) |
| `blogAuthors` | array | no | [] | Author names to match against the post's contributors, e.g. Rodolfo Brenes. Multiple names are merged. (mode=blogs) |

14 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "includeBodyText": false,
  "includeEventLog": false,
  "mode": "whatsNew"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.5:

| Field | Label |
|---|---|
| `headline` | Headline |
| `title` | Title |
| `service` | Service |
| `region` | Region |
| `status` | Status |
| `publishedAt` | Published At |
| `lastUpdatedAt` | Last Updated At |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/aws-launches-blog-posts-and-service-health-tracker.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
