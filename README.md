<h1 align="center">Emberlane Home Co.: Customer Acquisition Cost Analysis</h1>

<p align="center">
<b>What does it cost a direct-to-consumer home-goods brand on Shopify to win a new customer, and which channels are worth the money? <i>(Work in progress: the headline result goes here once the analysis is done.)</i></b>
</p>

<p align="center">
<code>Python</code> · <code>pandas</code> · <code>Matplotlib</code> · <code>Jupyter</code> · <code>Marketing attribution</code> · <code>CAC analysis</code> · <code>Data cleaning</code>
</p>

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
| **Markets** | US, Canada, UK and Australia |

Column definitions are in the [data dictionary](docs/data_dictionary.md).

---

## 3. Approach

*All six notebooks are done.*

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

*To come.*

---

## 5. Recommendations

*To come.*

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
