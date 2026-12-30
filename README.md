<h1 align="center">Emberlane Home Co.: Customer Acquisition Cost Analysis</h1>

<p align="center">
<img src="reports/figures/q19_partner_vs_paid_cac.png" width="900" alt="Cost per new customer by source: pop-up events, influencers and the ad platforms">
</p>

<p align="center">
<b>What a new customer really costs a direct-to-consumer home-goods brand on Shopify ($1.85M of marketing, 46.8K new customers, Dec 2022 – Nov 2026). Blended CAC rose from $34 to $42 in two years, mostly because ad clicks got dearer; the ad platforms claim 1.4–2.4 times the customers Shopify records; and pop-up events ($28) and the best creators win customers far more cheaply than paid social.</b>
</p>

<p align="center">
<code>Python</code> · <code>pandas</code> · <code>Matplotlib</code> · <code>Jupyter</code> · <code>Marketing attribution</code> · <code>CAC analysis</code> · <code>Data cleaning</code>
</p>

---

## In 30 seconds: question → insight → action

| Business question | What the data shows | Recommended action |
|---|---|---|
| What does a new customer cost? | **Blended CAC rose from $34.11 (2023) to $42.19 (2025)**, $41.57 so far in 2026. Spend roughly doubled; new customers grew 69%. | Track CAC on Shopify's numbers every month, and judge channels against it. |
| Can we trust the ad dashboards? | Meta claims **2.4 purchases for every new customer Shopify credits to it**, TikTok 2.2, Google 1.4, and the gap is widening. Read off the dashboards, Meta's CAC looks like $26; on Shopify's numbers it is $63. | Set budgets on Shopify-based CAC, never on platform-reported CAC. |
| Which paid campaigns are worth it? | Google brand search costs **$28** per new customer, Meta prospecting $58, TikTok $79, Meta retargeting **$137**. | Move money out of Meta retargeting and test cutting TikTok and Pinterest. |
| Does spending more push CAC up? | **Not within a year:** months with bigger budgets brought proportionally more customers. CAC rose because **cost per click rose 17–19%** on Google and Meta. | Don't cut budget to fix CAC; improve the mix and conversion instead. |
| Are influencers and pop-ups worth it? | Pop-ups win customers at **$28**, the cheapest of any source. Influencers cost **$49** when their discount codes are counted, but $147 by tagged link alone. | Book more pop-ups; re-book the creators under about $50 and drop the rest. |

---

## 1. The problem

> *"We want to grow, which means spending more on marketing. But Meta, Google and TikTok each claim credit for more sales than we actually make, and we also pay influencers, run pop-up stalls and pay for creative, software and SEO. We need to know what a new customer really costs us, and which channels are worth more money."*

This is the second project in a series on Emberlane Home Co. The first, [emberlane-shopify-sales-analytics](https://github.com/Votien-Inc/emberlane-shopify-sales-analytics), built a dashboard showing how the business performs. This one answers seven questions about **marketing efficiency** (Q13–19): where new customers come from, what each one costs by channel, how far the ad platforms over-report, and whether costs rise as spend grows.

The questions, definitions and data sources are in [docs/business_questions.md](docs/business_questions.md).

---

## 2. The data

| | |
|---|---|
| **Source** | Shopify, Meta Ads, Google Ads, TikTok Ads, GA4, two 3PL warehouses, monthly FX rates and a finance sheet of other marketing costs (a synthetic dataset; see the [disclaimer](#data-disclaimer)) |
| **Time range** | December 2022 – November 2026 (4 years) |
| **Markets** | US, Canada, UK and Australia, converted to USD and shown without sales tax |
| **After cleaning** | 81,740 valid orders · 46,805 new customers · $1,845,283 of marketing spend (media $1.40M, partner fees $220K, support costs $225K) |

The exports carry the kinds of problems real platform data has. Each fix is counted in `cleaning_log.csv` and `cleaning_log_spend.csv`, which the notebooks create:

- **Customers were counted once.** 1,832 duplicate accounts were merged and 3,217 guest checkouts linked to an account, so each person's first order, and the channel that won it, is counted once.
- **Tracking tags were made consistent.** Mixed spellings of the same source (`fb`, `ig`, `meta`; `adwords`, `google`) were standardised on 25,283 orders, the `+` lost from 6,417 campaign names was restored, and 1,887 orders with a Google click ID but no tags were credited to Google Ads.
- **Ad reports were matched to Shopify.** Google's report-total rows were removed (and used to check the cleaned data to within $1), Meta's 15 duplicated rows were dropped, and a relaunched Meta campaign was mapped back to its original tag. Every campaign in the spend reports now matches a campaign in Shopify's tags.
- **The finance sheet was cleaned:** a duplicated influencer invoice removed, money and month formats standardised, and a credit note kept as a negative cost.

Column definitions are in the [data dictionary](docs/data_dictionary.md).

---

## 3. Approach

```
Raw exports → Clean orders, customers and spend → Credit each new customer to a channel → Join spend to customers → CAC by channel, campaign, creator and event
```

| Notebook | What it does | Questions |
|---|---|---|
| [`01_clean_and_model`](notebooks/01_clean_and_model.ipynb) | Clean the Shopify exports, merge duplicate customers, and give every order a channel from its tracking data (UTM tags, then ad click IDs, then the referring site); each new customer takes the channel of their first order | Foundation |
| [`02_marketing_spend`](notebooks/02_marketing_spend.ipynb) | Clean the Google, Meta and TikTok reports and the finance sheet into one table of monthly spend by channel, campaign type and cost type (media, partner fees, support costs), checked against Google's own report totals | Foundation |
| [`03_acquisition_and_cac`](notebooks/03_acquisition_and_cac.ipynb) | Acquisition mix, blended CAC, paid CAC by channel and campaign type, fully-loaded CAC | Q13, Q14, Q15, Q17 |
| [`04_platform_vs_shopify`](notebooks/04_platform_vs_shopify.ipynb) | Platform-reported conversions vs the new customers Shopify actually records | Q16 |
| [`05_spend_vs_cac`](notebooks/05_spend_vs_cac.ipynb) | Whether CAC rises in months with higher spend | Q18 |
| [`06_influencers_and_popups`](notebooks/06_influencers_and_popups.ipynb) | Cost per customer for each creator and pop-up event | Q19 |

---

## 4. Results

All figures come from the notebooks and cover December 2022 to November 2026. A **new customer** is a person's first valid order; it is credited to the **last click** before that order (see [business_questions.md](docs/business_questions.md) for the full definitions).

### Where new customers come from and what they cost (notebook 3)

1. **Paid ads still win the most new customers, but less so each year.** Their share fell from 61% in early 2023 to 49–51% in 2026. Google fell from 31.0% of new customers in 2023 to 25.3%, Meta from 27.4% to 22.6%, while Direct and Email grew.
2. **Blended CAC rose by about a quarter in two years:** $34.11 in 2023, $37.94 in 2024, $42.19 in 2025 and $41.57 in January–November 2026.
3. **Paid CAC varies more than threefold by campaign type.** Brand search $28, Shopping $42, Non-brand search $45, Performance Max $48, Meta prospecting $58, TikTok $79, the Pinterest test $85, Meta retargeting $137. It has risen every year on every platform.
4. **Support costs add 11–16% to blended CAC.** Creative, SEO and the email and SMS platform took blended CAC from $36.45 to $42.19 in 2025, and their share is growing.

<p align="center"><img src="reports/figures/q14_blended_cac.png" width="800" alt="Blended CAC by month"></p>
<p align="center"><img src="reports/figures/q15_paid_cac_by_campaign_type.png" width="800" alt="Paid CAC by campaign type"></p>

<details>
<summary><b>More charts: acquisition mix, paid CAC by platform, fully-loaded CAC</b></summary>
<p align="center"><img src="reports/figures/q13_acquisition_mix.png" width="800" alt="Share of new customers by channel group"></p>
<p align="center"><img src="reports/figures/q15_paid_cac_by_channel.png" width="800" alt="Paid CAC by platform and year"></p>
<p align="center"><img src="reports/figures/q17_fully_loaded_cac.png" width="800" alt="CAC before and after support costs"></p>
</details>

### How far the ad platforms over-report (notebook 4)

5. **Every platform claims more customers than Shopify credits to it.** For each new customer Shopify credits, Google claims 1.42 purchases, TikTok 2.23 and Meta 2.42. Together the three claim purchases equal to 59% of all online orders; Shopify credits them with 39%.
6. **Read off the dashboards, CAC looks far cheaper than it is:** $26 against $63 on Meta, $35 against $79 on TikTok, $31 against $44 on Google.
7. **The gap is widening.** Meta's claims per new customer rose from 2.00 in 2023 to 2.73 in 2026. Retargeting and brand search look best on the dashboards because they mostly reach people who were already buying: only 20% and 41% of the orders credited to them come from new customers.

<p align="center"><img src="reports/figures/q16_platform_vs_shopify_cac.png" width="800" alt="Platform-reported vs Shopify CAC"></p>

<details>
<summary><b>More charts: over-counting by year</b></summary>
<p align="center"><img src="reports/figures/q16_overcount_by_year.png" width="800" alt="Claimed purchases per Shopify new customer by year"></p>
</details>

### Whether more spend means dearer customers (notebook 5)

8. **Within a year, no.** Holding the year and calendar month fixed, a 1% rise in spend brought about 1% more new customers on Google, Meta and TikTok, so CAC stayed flat in months with bigger budgets. November had the highest spend and one of the lowest CACs.
9. **CAC rose because clicks got dearer.** From 2023 to 2026, cost per click rose 18.9% on Google and 17.4% on Meta, while new customers per click fell only 5–6%.

<p align="center"><img src="reports/figures/q18_cac_drivers.png" width="800" alt="Cost per click, conversion and CAC indexed to 2023"></p>

<details>
<summary><b>More charts: monthly spend vs CAC</b></summary>
<p align="center"><img src="reports/figures/q18_spend_vs_cac.png" width="900" alt="Monthly spend vs paid CAC by platform"></p>
</details>

### Influencers and pop-up events (notebook 6)

10. **Pop-up events are the cheapest source of new customers: $28.20 each.** 19 booths cost $29,500 and brought 1,046 new customers. Each booth brought 46–66 new customers whatever its fee, so the fee alone decided its CAC ($12 to $42).
11. **Influencer CAC is $49 if discount codes count, $147 by tagged link alone.** Only 1,080 new customers came through creators' links, but 3,221 used a link or a code; most code users were credited by last click to Organic social or Direct.
12. **Creators vary more than fourfold.** Three beat blended CAC ($14, $25 and $30) and 11 of 18 beat Meta ads; two cost more than any ad platform ($108 and $174).

<p align="center"><img src="reports/figures/q19_influencer_cac.png" width="800" alt="CAC per creator, two ways"></p>

---

## 5. Recommendations

1. **Measure CAC on Shopify's numbers, not the ad dashboards.** Platform-reported CAC is less than half the real figure on Meta and TikTok. Review blended and per-channel CAC monthly from Shopify orders.
2. **Cut Meta retargeting first.** At $137 per new customer it is the most expensive line in the budget, and most of what it is credited with are returning customers. Test cutting it by half and watch total new customers.
3. **Protect Google search and Shopping**, the cheapest paid customers ($28–45). Treat brand search with care: some of those customers would have come anyway.
4. **Test whether TikTok and Pinterest earn their place.** Both cost about twice Google's CAC. Run TikTok at a lower budget, or with a holdout region, before renewing.
5. **Don't cut total budget to bring CAC down.** Bigger months were not less efficient; CAC rose because ad auctions got dearer. The levers are the channel mix and the conversion rate once people click.
6. **Book more pop-up events and negotiate fees.** They are the cheapest source of new customers and every booth brought in a similar crowd, so the cheaper fairs give the best CAC.
7. **Keep the creators who deliver and drop the rest.** Re-book creators whose links and codes bring customers under about $50 (@the.calm.corner, @decorwithdiego, @willow.wren.home, @freya.finds, @linenandlight, @isla.interiors and @nestingwithnora), and stop paying the bottom few. Judge them on code use, not link clicks.
8. **Keep support costs in view.** They add 11–16% to blended CAC and are growing faster than media.

### Limitations

- **Last click is one view of the truth.** It under-credits channels that start a customer's journey (TikTok, prospecting, influencers) and over-credits ones that close it (brand search, Direct). Only incrementality tests, such as holdout regions, can show what each channel truly adds.
- **Cost, not value.** A cheap customer who never returns may be worth less than a dear one who does. What each channel's customers are worth over time (LTV) is the subject of the next project.
- **Synthetic dataset.** The figures demonstrate the method and its business use, not results for a real store.

---

## 6. How to run

**Requirements:** Python 3.10+

```bash
git clone https://github.com/Votien-Inc/emberlane-shopify-cac-analysis.git
cd emberlane-shopify-cac-analysis
python -m venv .venv
.venv\Scripts\activate          # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter lab
```

Run the notebooks in `notebooks/` in order. The notebooks use paths relative to `notebooks/`, so open them from inside the repository. Notebook 1 rebuilds `data/processed/`.

### Repository structure

```
emberlane-shopify-cac-analysis/
├── data/
│   ├── raw/            # 13 source exports (Shopify, ad platforms, GA4, 3PLs, FX, finance)
│   └── processed/      # Cleaned tables (created by the notebooks, not committed)
├── notebooks/
│   ├── 01_clean_and_model.ipynb
│   ├── 02_marketing_spend.ipynb
│   ├── 03_acquisition_and_cac.ipynb
│   ├── 04_platform_vs_shopify.ipynb
│   ├── 05_spend_vs_cac.ipynb
│   └── 06_influencers_and_popups.ipynb
├── docs/
│   ├── business_questions.md
│   └── data_dictionary.md
├── reports/
│   └── figures/        # Charts used in this README
├── requirements.txt
└── README.md
```

---

### Data disclaimer

This project uses a **synthetic dataset**. Emberlane Home Co., its customers and its transactions are not real and do not represent any actual business. All names, emails and phone numbers are made up. The data was built to behave like real platform exports, including their data-quality problems. Figures are in US dollars (USD).

---

I can do the same for your business: *bring your Shopify and ad platform data together, show what each new customer really costs by channel, and tell you where your next marketing dollar should go.*

Invite to work on [Upwork](https://www.upwork.com/freelancers/uv23o9) · Reach out on [LinkedIn](https://www.linkedin.com/in/vince-okumu23/) · Or send me an email at vinny.otieno23@gmail.com

**Vincent Okumu** · Data Analyst

*Open to freelance Python, marketing analytics and e-commerce analytics work.*
