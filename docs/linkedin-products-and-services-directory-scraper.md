# LinkedIn Products & Services Directory Scraper: free n8n workflow

A free n8n workflow that runs the [LinkedIn Products & Services Directory Scraper](https://apify.com/xyrelith-data/linkedin-products-services-directory) Apify Actor and returns `providerName`, `productName`, `serviceCategoryName`, `category`, `rating` and more as clean, deduped rows for Google Sheets or your next node.

- Job: LinkedIn products scraper
- Platform: LinkedIn
- Workflow file: [workflows/linkedin-products-and-services-directory-scraper.json](../workflows/linkedin-products-and-services-directory-scraper.json) (import link: `https://scraperfinder.com/n8n/linkedin-products-and-services-directory-scraper.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/linkedin-products-and-services-directory-scraper/
- Actor: https://apify.com/xyrelith-data/linkedin-products-services-directory
- Agent skill for the same Actor: https://scraperfinder.com/skills/linkedin-products-and-services-directory-scraper/

## What it does

Scrape LinkedIn's public Services marketplace and Products catalog. Get service providers by category and US city, or products by category, search and URL, with ratings, reviews, vendors, target roles, customers and related products. No login needed.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | services | Which LinkedIn public directory to scrape. |
| `serviceCategories` | array | no | [] | Service categories as slugs, display names or URLs, e.g. `accountants`, `Graphic Design`, or `https://www.linkedin.com/services/graphic-designers`. |
| `serviceCities` | array | no | [] | Optional city pages per category, e.g. `us/newark-nj`, `newark-nj`, or a full `/services/accountants/us/newark-nj` URL. LinkedIn's guest city index currently lists US cities only. |
| `serviceKeyword` | string | no |  | Keep only providers whose name, services, summary or location contains this text (case-insensitive). |
| `minRating` | number | no |  | Drop rated providers below this average rating (0-5). Providers with no displayed rating are kept. |
| `hasReviewsOnly` | boolean | no | false | Keep only providers with at least one displayed review. |
| `productCategories` | array | no | [] | Product categories as slugs, display names or URLs, e.g. `customer-relationship-management-software` or `Recruiting Software`. |
| `productSearchQueries` | array | no | [] | Keywords for LinkedIn's public product search, e.g. `crm`, `payroll`, `analytics`. |
| `productUrls` | array | no | [] | Direct product pages, e.g. `https://www.linkedin.com/products/salesforce-sales-cloud/` or `salesforce-sales-cloud`. |
| `includeAllProductCategories` | boolean | no | false | When no product target is supplied, walk every category in the public browse index instead of the products home page. |
| `includeProductDetails` | boolean | no | true | Enrich each product with its public detail page: intended roles, website, media titles, featured customers, similar products and the vendor portfolio. |
| `includeCategoryInsights` | boolean | no | true | Attach the category's total product count and its 'Used by' job-title counts to each product. |

6 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "serviceCategories": [
    "accountants"
  ],
  "includeProductDetails": false,
  "includeCategoryInsights": false,
  "maxItems": 25,
  "rehostImages": false,
  "mode": "services"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 1.0.5:

| Field | Label |
|---|---|
| `providerName` | Provider Name |
| `productName` | Product Name |
| `serviceCategoryName` | Service Category Name |
| `category` | Category |
| `location` | Location |
| `rating` | Rating |
| `vendorName` | Vendor Name |

The full dataset has 2 more fields; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** drops identical rows (this output has no stable row ID).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/linkedin-products-and-services-directory-scraper.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
