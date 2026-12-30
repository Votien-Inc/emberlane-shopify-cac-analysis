# Business questions

The owner of Emberlane Home Co. wants to **scale the business further**. The first project ([emberlane-shopify-sales-analytics](https://github.com/Votien-Inc/emberlane-shopify-sales-analytics)) showed how the business performs today. Scaling means spending more to win new customers, so this repository asks the next question: **what does it cost to acquire a customer, and where do they come from?**

## Tier 3: Marketing efficiency (CAC)

| # | Question | Metric / visual | Main sources |
|---|---|---|---|
| 13 | Where do our new customers come from, and how is that mix changing over time? | New customers by first-order channel, by month | orders (channel worked out from tracking data), customers |
| 14 | What is blended CAC (all marketing spend ÷ all new customers), and how is it trending? | Blended CAC, monthly | all spend files, orders |
| 15 | What is paid CAC by channel and by campaign type, such as Meta prospecting vs retargeting, Google brand vs non-brand vs Performance Max, and TikTok? | CAC by channel, monthly trend | ad platform reports, other costs, orders |
| 16 | How far apart are the ad platforms' reported conversions and the new customers we actually see in Shopify? | Platform-reported purchases ÷ Shopify new customers, by platform | ad platform reports, orders |
| 17 | What does CAC look like once creative, software and SEO costs are included? | Paid CAC vs fully-loaded CAC | other costs |
| 18 | How does CAC change with spend levels: when we spend more in a month, does CAC rise? | Spend vs CAC scatter, by channel | ad platform reports, orders |
| 19 | Are influencer partnerships and pop-up markets worth their fees per customer acquired? | CAC per creator and per event; ranking of creators | other costs, discount codes, POS orders |

## Key definitions

These are working definitions. Notebook 1 and the data dictionary record the final rules.

- **New customer:** a customer's first valid order (not cancelled, not wholesale, not a test), after duplicate accounts are merged. The rules are the same as in the first project.
- **Acquisition channel:** the channel of the customer's **first** order, read from the UTM parameters and click IDs in its landing page, then the referring site. This is last-click attribution on the first order, so a customer who saw a Meta ad and later searched for the brand on Google is credited to Google.
- **Blended CAC:** all marketing spend in a month ÷ all new customers that month, whatever their channel.
- **Paid CAC:** a channel's ad spend ÷ the new customers attributed to that channel.
- **Fully-loaded CAC:** paid CAC plus the costs that support acquisition but are not media spend (creative production, software, SEO).

## Covered in the follow-up repositories

| Part | Focus | Questions |
|---|---|---|
| 3 | Customer value: repeat rates, cohort retention, historical and predictive LTV | Q20–25 |
| 4 | Scaling decisions: LTV:CAC, payback, incrementality tests, budget allocation, international expansion | Q26–33 |
