# Alibaba RFQ Buyer Request Lead Finder: free n8n workflow

A free n8n workflow that runs the [Alibaba RFQ Buyer Request Lead Finder](https://apify.com/xyrelith-data/alibaba-rfq-buyer-lead-finder) Apify Actor and returns `subject`, `buyerCountry`, `buyerCountryCode`, `quantity`, `quantityUnit` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Alibaba RFQ buyer request lead
- Platform: Alibaba
- Workflow file: [workflows/alibaba-rfq-buyer-request-lead-finder.json](../workflows/alibaba-rfq-buyer-request-lead-finder.json) (import link: `https://scraperfinder.com/n8n/alibaba-rfq-buyer-request-lead-finder.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/alibaba-rfq-buyer-request-lead-finder/
- Actor: https://apify.com/xyrelith-data/alibaba-rfq-buyer-lead-finder
- Agent skill for the same Actor: https://scraperfinder.com/skills/alibaba-rfq-buyer-request-lead-finder/

## What it does

Collect public Alibaba.com buying requests (RFQs) by keyword, category, buyer country, quantity, freshness and RFQ type, with full detail enrichment and a monitor mode that returns only new leads.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | Search Alibaba buying requests, monitor them for new leads, or open specific RFQ URLs and IDs. |
| `searchQueries` | array | no | ["led light"] | One or more product or sourcing keywords, for example "led light" or "solar panel". Each keyword is searched separately and duplicate RFQs are returned once. |
| `searchUrls` | array | no | [] | Alibaba RFQ list URLs whose own filters and page number you want to keep, for example a URL copied from sourcing.alibaba.com/rfq/rfq_search_list.htm. |
| `rfqUrls` | array | no | [] | Used by mode "Open RFQ URLs or IDs". Paste sourcing.alibaba.com/rfq_detail.htm links or numeric RFQ IDs. |
| `maxItems` | integer | no | 100 | Hard cap on the total number of RFQs returned across all keywords, URLs and filters. Alibaba lists up to 5,000 RFQs per search (250 pages of 20). |
| `maxPagesPerSource` | integer | no | 25 | How many 20-RFQ list pages to read for each keyword, URL and filter combination. The site stops at page 250 per search. |
| `sortBy` | string | no | newest | Newest first puts the freshest buying requests at the top. Best match follows Alibaba's relevance order. |
| `postedWithin` | string | no | any | Only return RFQs posted inside this window. "Older than 7 days" returns requests posted before the last seven days. |
| `buyerCountries` | array | no | [] | Keep RFQs from these buyer countries. Use two-letter codes such as US, UK, DE or full names such as Germany. |
| `categoryIds` | array | no | [] | Keep RFQs in these Alibaba category IDs, for example 39 for Lights & Lighting. Category IDs appear in the category filter links on Alibaba's RFQ page. |
| `quantityMin` | integer | no |  | Lowest quantity the buyer asks for. Alibaba applies this to the requested quantity. |
| `quantityMax` | integer | no |  | Highest quantity the buyer asks for. Leave empty for no upper bound. |

8 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "maxItems": 25,
  "fetchQuoteActivity": false
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.7:

| Field | Label |
|---|---|
| `rfqId` | Rfq Id |
| `subject` | Subject |
| `buyerCountry` | Buyer Country |
| `buyerCountryCode` | Buyer Country Code |
| `quantity` | Quantity |
| `quantityUnit` | Quantity Unit |
| `quotesLeft` | Quotes Left |
| `rfqLevel` | Rfq Level |
| `postedText` | Posted Text |
| `matchedKeyword` | Matched Keyword |

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/alibaba-rfq-buyer-request-lead-finder.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
