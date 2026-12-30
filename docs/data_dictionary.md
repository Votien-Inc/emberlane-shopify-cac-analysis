# Data dictionary

Columns are described as their source system exports them. Known quirks are noted only where a real export would document them. Data-quality problems found and fixed are documented in `notebooks/01_clean_and_model.ipynb` and logged to `data/processed/cleaning_log.csv`.

Store timezone: `America/New_York`. Store (reporting) currency: USD.

## shopify_customers_export.csv: one row per customer account

| Column | Description |
|---|---|
| Customer ID | Shopify customer ID (13 digits; increases with creation time). |
| First Name, Last Name | May be blank for email-only sign-ups. |
| Email | Login / contact email. |
| Accepts Email Marketing, Accepts SMS Marketing | Consent flags. |
| Phone | Optional. |
| Default Address City / Province Code / Country Code / Zip | Default address. Blank for sign-ups who never checked out. |
| Total Spent | Lifetime spend snapshot in shop currency (USD), net of refunds. |
| Total Orders | Lifetime order count snapshot. |
| Tags | Comma-separated: `newsletter`, `VIP`, `wholesale`, `popup-YYYY-MM`, `popup-signup`, `test`. |
| Note | Free text (wholesale account notes). |
| Created At | When the account was created. Newsletter sign-ups can create an account long before their first order. |

## shopify_orders_export.csv: one row per order

| Column | Description |
|---|---|
| Id | Shopify order ID (primary key; joins line items and refunds). |
| Name | Order number shown to customers, `#1001` upward. Joins the 3PL files. |
| Email | Email entered at checkout. |
| Customer ID | Customer account. Blank for guest checkouts. |
| Financial Status | `paid`, `partially_refunded`, `refunded`, `voided`, `pending`. |
| Fulfillment Status | `fulfilled`, `unfulfilled`. |
| Currency | Presentment currency: USD, CAD, GBP, AUD. All money columns are in this currency. |
| Subtotal | Sum of line price x quantity, before discount. |
| Shipping | Shipping charged to the customer. |
| Taxes | Sales tax / GST / HST (US, CA, added on top) or VAT/GST included in price (GB, AU). |
| Total | Amount charged = Subtotal - Discount Amount + Shipping (+ Taxes where tax is not included). |
| Discount Code, Discount Amount | Order-level discount. Codes: `WELCOME10`, `THANKYOU15`, `BFCMyy`, `SUMMER20yy`, `MOM15`, `POPUP10`, affiliate codes (`…12`), influencer codes (`…15`). |
| Shipping Method | Standard, Express, International, Local Pickup, POS, Freight. |
| Created at | Order timestamp. |
| Cancelled at, Cancel Reason | Set when the order was cancelled. |
| Payment Method | `shopify_payments`, `shop_pay`, `paypal`, `gift_card`, `pos_card`, `cash`, `manual`. |
| Refunded Amount | Total refunded on this order (order currency). |
| Source | `web`, `pos` (pop-up markets), `shopify_draft_order` (B2B/wholesale). |
| Landing Site | First page of the session, including any `utm_*` and click-ID (`gclid`, `fbclid`, `ttclid`, `epik`) parameters. |
| Referring Site | Referrer URL of that session. |
| Tags | `wholesale`, `test`, `popup`. |
| Location | Pop-up market name for POS orders. |
| Shipping Province, Shipping Country, Shipping Zip | Ship-to address. |

## shopify_order_line_items.csv: one row per order line

| Column | Description |
|---|---|
| Order ID | Joins orders.Id. |
| Line Item ID | Primary key. |
| Lineitem name | Product title, plus ` / Colour` for variants. |
| Lineitem sku | Joins products.SKU. |
| Lineitem quantity | Units. |
| Lineitem price | Unit price in the order currency. |
| Lineitem discount | Order discount allocated to the line. |
| Vendor | Always Emberlane Home Co. |

## shopify_products.csv: one row per SKU (with history rows)

| Column | Description |
|---|---|
| Handle, Title | Product identifiers. |
| SKU | `EMB-<CAT>-nnn`. |
| Product Category | Candles, Diffusers & Oils, Bedding, Bath & Towels, Kitchen & Dining, Home Decor, Gift Sets. |
| Price (USD) | Current USD list price (prices rose 6% on 2025-01-15). |
| Unit Cost (USD) | Landed cost per unit (COGS). |
| Weight (g) | Shipping weight. |
| Status | `active` / `archived`. Seasonal candles sell only from mid-September to December. |
| Created At, Updated At | Dates. |

## shopify_refunds.csv: one row per refund

| Column | Description |
|---|---|
| Refund ID | Primary key. |
| Order ID | Joins orders.Id. |
| Refunded At | Timestamp. |
| Amount | Amount refunded (order currency). |
| Reason | Free-text reason. |
| Restocked | Whether items went back into stock. |

## meta_ads_campaign_daily.csv: Meta Ads Manager, campaign x day

`Reporting starts`, `Reporting ends`, `Campaign name`, `Amount spent (USD)`, `Impressions`, `Link clicks`, `Purchases`, `Purchases conversion value`.

Campaign naming: `PROS_*` = prospecting (new-customer acquisition), `RT_*` = retargeting. Purchases are Meta-attributed: 7-day click and 1-day view, all customers.

## google_ads_campaign_report.csv: Google Ads campaign report

The standard UI download has a title block above the header and total rows at the bottom.
Columns: `Day`, `Campaign`, `Campaign type` (Search, Shopping, Performance Max), `Currency code`, `Cost`, `Impr.`, `Clicks`, `Conversions` (data-driven attribution, fractional), `Conv. value`.
`Search | Brand` captures people already searching for the brand name.

## tiktok_ads_daily.csv: TikTok Ads Manager, campaign x day

`stat_time_day`, `campaign_name`, `spend` (USD), `impressions`, `clicks`, `conversions`, `total_purchase_value`. Starts 2024-03-04.

## other_marketing_costs.csv: finance sheet of off-platform marketing costs

| Column | Description |
|---|---|
| month | Month incurred. |
| category | Influencer, Affiliate, Events, Paid Social (Pinterest test), Software, Creative, SEO / Content. |
| description | Invoice line. Influencer rows name the creator. |
| amount_usd | Cost in USD. |
| notes | Influencer discount code, event date, and similar. |

## ga4_traffic_acquisition_daily.csv: GA4 Traffic acquisition report, by day

`Date`, `Session source / medium`, `Sessions`, `Total users`, `New users`, `Engaged sessions`, `Add to carts`, `Checkouts`, `Ecommerce purchases`, `Purchase revenue` (USD). Excludes POS and wholesale.

## 3pl_fulfillright_invoices_2022_2024.csv: 3PL #1, shipments until 31 May 2024

`Order #` (= orders.Name), `Ship Date` (MM/DD/YYYY), `Carrier`, `Service`, `Weight (oz)`, `Pick Fee`, `Pack Materials`, `Postage`, `Total` (USD).

## 3pl_parcelwise_invoices_2024_2026.csv: 3PL #2, shipments from 1 June 2024

`client_order_ref` (`EMB-` + order number), `shipped_at` (UTC), `carrier_service`, `billable_weight_lb`, `fulfillment_fee`, `postage_cost`, `surcharges` (peak, residential), `total_cost_usd`, `is_reship`.

## fx_rates_monthly.csv

`month` (YYYY-MM), `currency` (CAD, GBP, AUD), `usd_per_unit`. Multiply a local amount by the rate to get USD.

## Useful business facts

- Shopify Payments fees: 2.9% + $0.30 per online order (2.7% for POS). These fees are not in any file, so apply them if you model contribution margin.
- Free US shipping threshold: $75 until 2025-02-28, then $85. The standard shipping fee was $6.95, then $7.95.
- Store launch: 2022-12-01, so every customer's first order is inside the data. There is no left-censoring.
- Data cut-off: 2026-11-30. Recent cohorts are right-censored.

---

# Processed tables

Created in `data/processed/` by notebooks 1–6 (not committed; run the notebooks in order to rebuild them). Money is USD excluding sales tax/VAT; timestamps are store-local.

## fact_orders: one row per order

Test orders are removed. Wholesale and cancelled orders stay in the table, flagged.

| Column | Description |
|---|---|
| order_id, order_number | Shopify order ID and order number (without `#`). |
| order_ts, order_date, order_month | Order timestamp, date and `YYYY-MM` month. |
| customer_key | Resolved person: the oldest Customer ID among merged accounts, or `guest:<email>` for guest-only buyers. |
| customer_order_seq | 1 for a person's first valid order, 2 for the second, and so on. Blank for orders that are not valid. |
| is_first_order | True on the order that makes the person a new customer. |
| country, currency, fx_rate | Shipping country, order currency and the USD rate used. |
| gross_sales_usd, discount_usd, net_sales_usd | Order value before and after discounts, ex-tax. |
| financial_status | Cleaned Shopify status (paid, refunded, partially_refunded, voided, pending). |
| is_cancelled, is_wholesale, in_scope, is_valid | In scope = not wholesale. Valid = in scope and not cancelled. |
| source, pos_location | `web`, `pos` or `shopify_draft_order`; for POS orders, the pop-up event. |
| discount_code, discount_type | Upper-cased code and its type (Welcome, Loyalty, Black Friday, Seasonal sale, Pop-up, Influencer, Affiliate, None). |
| influencer_code | The code if it belongs to a creator in the finance sheet, else blank. Does not affect the channel. |
| utm_source, utm_medium, utm_campaign | Standardised UTM tags from the landing page (`meta` covers Facebook and Instagram; mediums grouped as paid, email, sms, affiliate, influencer, social). |
| click_id_platform | Platform of any ad click ID in the landing page (`gclid` google, `fbclid` meta, `ttclid` tiktok, `epik` pinterest). |
| referrer_host | Referring site without `www.`, `l.` or `m.`. |
| attribution_rule | Which rule set the channel: `1 POS`, `2 UTM`, `3 Click ID`, `4 Referrer`, `5 Direct`. |
| channel | Google Ads, Meta Ads, TikTok Ads, Pinterest Ads, Influencer, Affiliate, Pop-up event, Email, SMS, Organic search, Organic social, Referral, Direct. |
| channel_group | Paid ads, Partners, Owned, Organic. |
| campaign | UTM campaign; for pop-ups, the event name. |
| campaign_type | Google: Search - Brand, Search - Non-brand, Performance Max, Shopping, Untagged. Meta: Prospecting, Retargeting. TikTok and Pinterest: Prospecting. Blank for unpaid channels. |

## dim_customers: one row per new customer

Every person with at least one valid order, described by that first order.

| Column | Description |
|---|---|
| customer_key | As in `fact_orders`. |
| first_order_id, first_order_date, first_order_month, first_order_country | The first valid order. |
| acquisition_channel, acquisition_channel_group, acquisition_campaign, acquisition_campaign_type, attribution_rule | Channel fields of the first valid order. |
| first_discount_code, first_discount_type, first_influencer_code | Discount used on the first order. |
| first_popup_event | Pop-up event of the first order, if bought at one. |
| first_order_net_sales_usd | Net sales of the first order. |
| n_accounts | Shopify accounts merged into this person (0 for guest-only buyers). |
| accepts_email, accepts_sms | True if any of the person's accounts accepts marketing. |
| is_guest_only | True if the person never had an account. |

## spend_daily: one row per ad platform, campaign and day (notebook 2)

Google Ads, Meta Ads and TikTok Ads. Pinterest has no daily export and appears only in `spend_monthly`.

| Column | Description |
|---|---|
| date, month | Day and `YYYY-MM` month. |
| channel | Google Ads, Meta Ads, TikTok Ads (same names as `fact_orders.channel`). |
| campaign_key | Campaign name in the format of `fact_orders.utm_campaign`. Meta's relaunched `PROS_ADV+_Shopping_v2` maps to `pros_advantage+_shopping`, the tag its ads kept. |
| campaign_type | Same values as `fact_orders.campaign_type`. |
| spend_usd, impressions, clicks | As reported by the platform. |
| platform_conversions, platform_conversion_value_usd | Purchases the platform credits to itself, by its own attribution rules (Google: data-driven, fractional; Meta: 7-day click and 1-day view). New and returning customers alike. |

## spend_monthly: one row per month, channel, campaign type and cost type (notebook 2)

Every marketing cost: the three ad platforms plus the finance sheet.

| Column | Description |
|---|---|
| month | `YYYY-MM`. |
| channel | Ad platforms and partner channels use the `fact_orders.channel` names. Support costs use Creative production, SEO agency, Email & SMS platform. |
| channel_group | Paid ads, Partners, Support. |
| cost_type | Media (ad spend), Partner fees (influencers, affiliates, pop-up booths), Support costs (creative, SEO, email and SMS platform). |
| campaign_type | As in `spend_daily`; Prospecting for Pinterest; blank for other costs. |
| source | Google report, Meta report, TikTok report or Finance sheet. |
| spend_usd | Cost in USD. Can be negative where a credit note exceeds the month's fees. |
| impressions, clicks, platform_conversions, platform_conversion_value_usd | Summed from `spend_daily`; blank for finance-sheet costs. |

## partner_costs: one row per influencer fee, credit note or pop-up booth fee (notebook 2)

| Column | Description |
|---|---|
| month | Invoice month, `YYYY-MM`. |
| partner_type | Influencer or Pop-up event. |
| partner | Creator handle (without `@`) or event name. |
| creator_utm | Creator handle in UTM format (dots replaced by underscores). |
| influencer_code | The creator's discount code, matching `fact_orders.influencer_code`. |
| event_date | Date of the pop-up event. |
| description | Invoice line from the finance sheet. |
| spend_usd | Fee in USD; a credit note is negative. |

## cac_monthly, cac_by_campaign_type, cac_by_campaign_type_monthly (notebook 3)

* `cac_monthly`: one row per month with new customers (all, and from paid ads), spend by cost type, creative spend, total spend, blended CAC and its 3-month rolling version.
* `cac_by_campaign_type`: one row per paid channel and campaign type, with all-time media spend, new customers (untagged Google customers shared out pro rata within each month), paid CAC, and paid CAC before that allocation.
* `cac_by_campaign_type_monthly`: the same spend and new customers by month, before dividing.

## spend_elasticity (notebook 5)

One row per platform (Google, Meta, TikTok) and regression specification (no controls, year fixed, calendar month fixed, both): the spend elasticity of monthly new customers, its standard error, and the implied change in CAC if spend doubles.

## influencer_cac, popup_cac (notebook 6)

* `influencer_cac`: one row per creator with posts paid for, total fees, first post month, new customers by tagged link (last click) and by link or discount code, and CAC on each basis.
* `popup_cac`: one row per pop-up booth (event and date) with the fee, new customers whose first order was rung up there on the day or the next, their first-order net sales, CAC, and first-order sales per fee dollar.

## cleaning_log, cleaning_log_spend

`table`, `step`, `rows_affected`: one row per cleaning step in notebook 1 and notebook 2 respectively.
