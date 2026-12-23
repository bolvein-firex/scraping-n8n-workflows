# Bulk Email Deliverability & SMTP Verification: free n8n workflow

A free n8n workflow that runs the [Bulk Email Deliverability & SMTP Verification](https://apify.com/nimbryxo-studio/bulk-email-deliverability-and-smtp-verification) Apify Actor and returns `email`, `verdict`, `confidence`, `riskLevel`, `recommendedAction` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Bulk email deliverability
- Platform: Bulk
- Workflow file: [workflows/bulk-email-deliverability-and-smtp-verification.json](../workflows/bulk-email-deliverability-and-smtp-verification.json) (import link: `https://scraperfinder.com/n8n/bulk-email-deliverability-and-smtp-verification.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/bulk-email-deliverability-and-smtp-verification/
- Actor: https://apify.com/nimbryxo-studio/bulk-email-deliverability-and-smtp-verification
- Agent skill for the same Actor: https://scraperfinder.com/skills/bulk-email-deliverability-and-smtp-verification/

## Watch the Short

- [Check hiring contact emails before outreach](https://www.youtube.com/shorts/1JEKtYkrUQY)

## What it does

Verify email lists with syntax, MX and A/AAAA fallback, disposable and role-based detection, typo suggestions, SPF/DMARC/DKIM domain health, best-effort SMTP mailbox probes, catch-all detection, risk scoring and a recommended action per address.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `emails` | array | no |  | One email address per item. You can paste a list here or use the text box below; if both are filled, the actor verifies both. Duplicates are removed case-insensitively. |
| `emailsText` | string | no |  | Paste a list separated by new lines, commas, semicolons or spaces. Useful for CSV exports and email lists. |
| `datasetId` | string | no |  | Optional Apify dataset ID. The actor reads one email per item from datasetEmailField, verifies those addresses, and can carry the original columns into each record. |
| `datasetEmailField` | string | no | email | Column name that holds the email address when datasetId is set. |
| `includeSourceFields` | boolean | no | false | When reading from a dataset, include the original row in sourceData so you can join the verification result back to your CRM export. |
| `verificationDepth` | string | no | standard | Basic checks syntax, MX records and the A/AAAA fallback. Standard adds disposable, role-based, free-provider and domain-health checks. |
| `concurrency` | integer | no | 10 | How many addresses are checked in parallel. Higher is faster, but mail servers may rate-limit SMTP probes. |
| `maxEmails` | integer | no | 10000 | Upper bound on unique addresses to verify in one run. Anything beyond this is skipped and reported in the run summary. |
| `maxEmailsPerDomain` | integer | no | 100 | Cap on addresses verified for the same domain. Extra addresses get an 'unknown' record explaining the cap instead of hammering one mail server. |
| `smtpTimeout` | number | no | 10 | Connect and response timeout for each SMTP probe. Use a lower value for fast scans and a higher value for slow mail servers. |
| `maxRetries` | integer | no | 2 | Extra attempts for temporary DNS, connection and SMTP 4xx failures, using exponential backoff. |
| `checkSmtp` | boolean | no | false | Run the best-effort SMTP mailbox probe even at basic or standard depth. Deep depth already includes it. |

2 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "emails": [
    "test@gmail.com"
  ],
  "verificationDepth": "basic"
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Output fields

Columns from the Actor's dataset schema, build 1.2.1:

| Field | Label |
|---|---|
| `email` | Email |
| `verdict` | Verdict |
| `confidence` | Confidence |
| `riskLevel` | Risk |
| `recommendedAction` | Action |
| `mxProvider` | MX Provider |
| `didYouMean` | Did You Mean |
| `reason` | Reason |

The full dataset has 17 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/bulk-email-deliverability-and-smtp-verification.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
