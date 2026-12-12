# Loblaws & No Frills Grocery Price Scraper

Extract structured data from [loblaws.ca](https://loblaws.ca) — grocery products from Loblaws, No Frills, Real Canadian Superstore and every other PC Express chain, per store or postal code. Get sale price with end date, unit price and UPC/GTIN for weekly deals, the full catalog or a keyword search.

**[Loblaws & No Frills Grocery Price Scraper on Apify →](https://apify.com/blackfalcondata/loblaws-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword. Filter by 🏬 grocery chain, 🗣️ language, description format, and more.

**Multiple input modes** — weekly offers or full catalog or keyword search. Switch modes without re-scraping.

**Detail enrichment** — Fetch full descriptions, structured metadata for each product.

**Incremental mode** — Only get new or changed products since your last run. Content hash per product — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run duplicate detection across runs. Build audit trails of how products evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per ${NOUN} to control output size and cost.

**Result cap** — Stop after N products (up to 100.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every product returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured products from loblaws.ca on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor products, track trends, and analyze market dynamics with structured, deduplicated data from loblaws.ca.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired ${NOUNS}. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per product is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "banner": "loblaw",
  "mode": "weeklyOffers",
  "maxResults": 100
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Search mode only: product keywords. Use a JSON array for several, e.g. ["milk","coffee"]. |
| `maxResults` | integer | `100` | Maximum products in total (0 = everything). |
| `startUrls` | array | `[]` | Optional: paste search, category, deals or product page URLs from Loblaws, No Frills, Real Canadian Superstore or another PC Express grocery site. Each URL becomes its own task; results are de-duplicated by product. |
| `banner` | enum | `"loblaw"` | Which PC Express grocery chain to collect. Store IDs and postal codes are looked up within this chain. Left empty, a start URL picks the chain from its site. |
| `language` | enum | `"en"` | Language of product names, descriptions and links. French suits Provigo and Maxi; every chain answers in both. |
| `mode` | enum | `"weeklyOffers"` | Weekly offers = the current flyer / deals. Catalog = the whole assortment (or the categories below). Search = products matching your keywords. |
| `categories` | array | `[]` | Category ids or category page URLs (e.g. 28003 or https://www.loblaws.ca/food/dairy-eggs/c/28003) for weekly offers or catalog. Leave empty for every department. |
| `postalCode` | string | — | Canadian postal code, e.g. M5V 2T6. Prices and stock come from the chain's store nearest it. Leave empty for the chain's default store. |
| `storeIds` | array | `[]` | One or more store ids of the chain, e.g. 1007. Each store is collected separately and every record carries its storeId. |
| `onlyOffers` | boolean | `false` | Drop products at their regular price. |
| `includeSponsored` | boolean | `false` | Keep the sponsored products the shop mixes into search and category pages. Off = only regular results. |
| `priceMin` | number | — | Lowest shelf price to keep, in Canadian dollars (CAD $). |
| `priceMax` | number | — | Highest shelf price to keep, in Canadian dollars (CAD $). |
| `inStockOnly` | boolean | `false` | Drop products the shop marks out of stock. |
| `includeDetails` | boolean | `true` | Open each product page for UPC/GTIN, the full category path, every image, ingredients, nutrition facts and country of origin. Off = faster runs with the listing fields only. |
| `descriptionMaxLength` | integer | `0` | Truncate description to N chars. 0 = no truncation. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `descriptionFormat` | enum | `"all"` | Pick a single description representation. `all` keeps every variant; `text` / `html` / `markdown` drop the others. |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Compare against previous run state. stateKey is optional — defaults to a value derived from search inputs (mode, categories, keywords, stores and filters) so different filter sets never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search universe. Leave empty to auto-generate from search inputs. |
| `skipReposts` | boolean | `false` | When incremental, skip products whose content matches an expired product from a prior run (cross-run duplicate detection). |
| `emitUnchanged` | boolean | `false` | When incremental mode is on, also emit listings whose content has not changed since the last run. |
| `emitExpired` | boolean | `false` | When incremental mode is on, also emit listings that were seen before but are no longer found. |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED products. Has no effect outside incremental mode. |
| `notificationLimit` | integer | `5` | Maximum number of products included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every product returns the same 98-field schema. Missing values are `null` — never omitted.

- `store`
- `banner`
- `product_id`
- `article_number`
- `name`
- `package_size`
- `parsed_package_size`
- `normalized_package_size`
- `price_unit`
- `is_on_sale`
- `sale_ends`
- `deal_type`
- `deal_text`
- `multi_buy_deal`
- `purchase_limit`
- `unit_price`
- `parsed_unit_price`
- `comparison_prices`
- `selling_type`
- `stock_status`
- `is_shoppable`
- `upc`
- `upcs`
- `badges`
- `is_sponsored`
- `image_url`
- `product_url`
- `location`
- `location_id`
- `location_name`
- `location_address`
- `location_city`
- `location_province`
- `location_postal_code`
- `location_coordinates`
- `location_phone`
- `search_term`
- `position`
- `productId`
- `gtin`
- `gtinRaw`
- `sku`
- `url`
- `portalUrl`
- `title`
- `brand`
- `imageUrl`
- `images`
- `category`
- `categoryPath`
- `description`
- `price`
- `regularPrice`
- `currency`
- `discountPercent`
- `isOnOffer`
- `offerLabel`
- `offerValidFrom`
- `offerValidUntil`
- `deposit`
- `multiBuyQty`
- `multiBuyPrice`
- `memberPrice`
- `offerType`
- `minQty`
- `lowestPrice30d`
- `isFromPrice`
- `packSize`
- `packUnit`
- `packCount`
- `unitSize`
- `isWeighed`
- `netWeight`
- `drainedWeight`
- `unitPrice`
- `unitPriceUnit`
- `unitPricePerKg`
- `unitPricePerLiter`
- `unitPriceRaw`
- `unitPriceComputed`
- `unitPriceMismatch`
- `unitPriceBasis`
- `unitSystem`
- `inStock`
- `storeId`
- `storeName`
- `nutrition`
- `allergens`
- `ingredients`
- `nutriscore`
- `countryOfOrigin`
- `searchQuery`
- `contentHash`
- `detailFetched`
- `scrapedAt`
- `source`
- `offerChange`
- `changeType`

---

## Sample output

One object per product. Here is a real example from a production run:

```json
{
  "store": "Loblaws",
  "banner": "loblaw",
  "product_id": "21425018_EA",
  "article_number": "21425018",
  "name": "Purfiltre Partially Skimmed Milk 1%",
  "package_size": "2 l",
  "parsed_package_size": {
    "raw": "2 l",
    "count": 1,
    "quantity": 2,
    "unit": "l",
    "total": 2
  },
  "normalized_package_size": {
    "value": 2000,
    "unit": "ml"
  },
  "price_unit": null,
  "is_on_sale": true,
  "sale_ends": "2026-12-23",
  "deal_type": "SALE"
}
```

*Truncated — full records contain 98 fields. See Output fields for the complete schema.*

**[Try Loblaws & No Frills Grocery Price Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/loblaws-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.001 |
| Result | $0.00059 |

See the [actor on Apify](https://apify.com/blackfalcondata/loblaws-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape loblaws.ca?**
Use this actor on Apify to extract structured data from loblaws.ca. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get loblaws.ca data as JSON, CSV, or Excel?**
The actor writes each product to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape loblaws.ca?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check loblaws.ca's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for ${NOUNS} extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each product gets a content hash. On subsequent runs, only new or changed products are emitted — saving time, compute, and storage. Expired products can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Loblaws & No Frills Grocery Price Scraper](https://apify.com/blackfalcondata/loblaws-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 12*
