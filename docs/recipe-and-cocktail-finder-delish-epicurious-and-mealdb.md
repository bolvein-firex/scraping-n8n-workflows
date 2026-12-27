# Recipe & Cocktail Finder: Delish, Epicurious & MealDB: free n8n workflow

A free n8n workflow that runs the [Recipe & Cocktail Finder: Delish, Epicurious & MealDB](https://apify.com/vexaloom-labs/multi-site-recipe-and-nutrition-data-extractor) Apify Actor and returns `source`, `name`, `ratingValue`, `totalTimeMinutes`, `recipeYield` and more as clean, deduped rows for Google Sheets or your next node.

- Job: Recipe & cocktail
- Platform: Recipe
- Workflow file: [workflows/recipe-and-cocktail-finder-delish-epicurious-and-mealdb.json](../workflows/recipe-and-cocktail-finder-delish-epicurious-and-mealdb.json) (import link: `https://scraperfinder.com/n8n/recipe-and-cocktail-finder-delish-epicurious-and-mealdb.json`)
- Workflow page with the setup steps: https://scraperfinder.com/n8n/recipe-and-cocktail-finder-delish-epicurious-and-mealdb/
- Actor: https://apify.com/vexaloom-labs/multi-site-recipe-and-nutrition-data-extractor
- Agent skill for the same Actor: https://scraperfinder.com/skills/recipe-and-cocktail-finder-delish-epicurious-and-mealdb/

## What it does

Extract recipes, cocktails, nutrition and articles from Delish, Epicurious, King Arthur Baking, Sprouts, TheMealDB, TheCocktailDB, DummyJSON, Wikibooks and food blogs. Search, browse categories, look up IDs or paste URLs; no login.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | How to find recipes. Search by keyword works across supported sites/databases; byUrls reads links you already have. |
| `searchQuery` | string | no | banana bread | What to search for, e.g. `banana bread`, `vegan dinner`, or `chicken curry`. Also used for recipe-name search on database sources. |
| `site` | string | no | all | One active supported site or recipe database, or `all` to search every active source. The database sources TheMealDB and TheCocktailDB also power byCategory, byArea, byIngredient… |
| `recipeUrls` | array | no | ["`https://www.epicurious.com/recipes/food/views/banana-bread"]` | Direct recipe/content-page URLs. Supported hosts are routed to their dedicated parser; any other food blog or recipe site with schema.org/Recipe JSON-LD or WordPress recipe markup… |
| `listingUrls` | array | no | [] | Category, tag or search-result pages. The actor extracts recipe links and follows page 2, 3, ... where the site exposes a page parameter. |
| `sitemapUrls` | array | no | [] | Sitemap.xml URLs. The actor walks sitemap indexes and keeps recipe-looking URLs. |
| `recipeIds` | array | no | [] | IDs for the selected database source: TheMealDB meal IDs (e.g. 52772), TheCocktailDB drink IDs (e.g. 11007), DummyJSON recipe IDs (e.g. 1) or Wikibooks page IDs/titles. |
| `category` | string | no |  | Source-specific category or tag. In byCategory mode this browses that category (TheMealDB/TheCocktailDB/DummyJSON/Wikibooks); in search modes it filters or narrows results. |
| `categoryText` | string | no |  | Any category or tag name not listed in the dropdown — e.g. a Sprouts category such as `Recipes` or any DummyJSON tag such as `Pesto pasta`. Overrides `category` when set. |
| `area` | string | no |  | TheMealDB cuisine/area to browse, e.g. `Italian`, `Mexican`, `Thai`. |
| `ingredient` | string | no |  | Ingredient name to browse, e.g. `chicken` (TheMealDB) or `vodka` (TheCocktailDB). |
| `alcoholic` | string | no | Alcoholic | TheCocktailDB alcoholic classification. |

18 more optional fields on the Actor's Input tab.

Starter input (edit it in **Configure input**):

```json
{
  "mode": "byUrls",
  "site": "epicurious",
  "fetchDetails": false,
  "maxItems": 1,
  "maxPages": 1,
  "maxTotalTimeMinutes": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxTotalTimeMinutes` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Output fields

Columns from the Actor's dataset schema, build 2.1.2:

| Field | Label |
|---|---|
| `source` | Source |
| `name` | Name |
| `ratingValue` | Rating Value |
| `totalTimeMinutes` | Total Time Minutes |
| `recipeYield` | Recipe Yield |
| `url` | Url |

The full dataset has 1 more field; open the Actor's Output tab for all of them.

## Nodes

Daily trigger → Configure input → Run Apify Actor → Normalize + dedupe → Rows ready → Google Sheets (optional, disabled)

**Normalize + dedupe** keeps one row per `url` (per record type when the Actor mixes them).

## Import

1. In n8n: **⋯ → Import from URL** and paste `https://scraperfinder.com/n8n/recipe-and-cocktail-finder-delish-epicurious-and-mealdb.json`.
2. Create a **Query Auth** credential (name `token`, value your Apify API token) and select it in **Run Apify Actor**.
3. Edit **Configure input**, then **Execute workflow**.

Public data only. Respect the target site's terms and local law.
