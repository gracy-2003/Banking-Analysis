# Banking Dashboard — Loan & Deposit Analytics

![MySQL](https://img.shields.io/badge/MySQL-Correlation%20%7C%20Aggregation-4479A1?logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20NumPy%20%7C%20Matplotlib-3776AB?logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX%20%7C%20Data%20Modeling-F2C811?logo=powerbi&logoColor=black)

Client-segmentation and correlation analysis over a **3,000-client banking portfolio**, delivered as a 4-page interactive Power BI dashboard that replaced manual spreadsheet reporting with live, cross-filtered KPIs — and surfaced a concrete deposit cross-sell opportunity.

**Stack:** MySQL · Python (Pandas, NumPy, Matplotlib) · Power BI (DAX, Data Modeling)

| At a glance | |
|---|---|
| **Clients analysed** | 3,000 |
| **Relationship tiers** | 4 (Private Bank, Commercial, Retail, Institutional) |
| **KPIs tracked** | 15+ |
| **Dashboard pages** | 4 |
| **Headline finding** | 456 high-income clients (~15% of portfolio) under-deposit by ~3pp |

---

## Problem

The portfolio's loan and deposit performance was being reported by hand in spreadsheets, one static view at a time. That made three questions hard to answer:

- Which client relationship tiers actually drive loan and deposit balances?
- What distinguishes a high-value client from an average one?
- Where is the bank under-penetrated — clients who borrow well but don't deposit?

## What I built

| Stage | What happened |
|---|---|
| **Segmentation** | Split **3,000 clients** across **4 relationship tiers** — Private Bank, Commercial, Retail, Institutional |
| **Feature engineering** | Engineered an **"Income Band"** feature (Low / Medium / High) via data binning, to make income comparable across tiers |
| **Correlation analysis** | Ran correlation analysis in **MySQL and Python (Pandas)** across income, savings, and loan/deposit variables to isolate what actually separates high-value clients |
| **Visualisation** | Built a **4-page Power BI dashboard** with **15+ KPIs** and cross-filtering, replacing the manual spreadsheet report with a live interactive one |

## Dashboard preview

**Home** — portfolio overview: client counts, total loans, total deposits, tier mix

![Home](Output/Home.png)

**Loan Analysis** — loan balances by tier, income band, and client profile

![Loan Analysis](Output/Loan%20Analysis.png)

**Deposit Analysis** — deposit balances and deposit-to-loan ratio by segment

![Deposit Analysis](Output/Deposit%20Analysis.png)

**Summary** — consolidated KPI view with cross-filters across every dimension

![Summary](Output/Summary.png)

## Key findings

- **Private Bank clients hold the highest total loan and deposit balances** of all four relationship tiers — the segment concentrates value on both sides of the balance sheet.
- **456 high-income clients (~15% of the portfolio) carry a deposit-to-loan ratio about 3 percentage points below the rest of the client base.** They borrow like high-value clients but don't deposit like them.
- That gap is the headline result: a clearly sized, clearly identified group to target with deposit products — a cross-sell opportunity the previous spreadsheet reporting could not see.
- Income band correlates with balances, but **relationship tier is the stronger segmentation lever** for product targeting.

## Skills demonstrated

| Area | Applied here |
|---|---|
| **Advanced SQL** | MySQL — joins, aggregation, `GROUP BY`, segment-level correlation queries |
| **Python** | Pandas, NumPy, Matplotlib — cleaning, data binning, correlation analysis, segment profiling |
| **BI & Visualization** | Power BI — DAX measures, data modeling, 15+ KPIs, cross-page filtering |
| **Statistics** | Correlation analysis across income, savings and loan/deposit variables |
| **Data Engineering** | ETL from raw CSV to segmented, analysis-ready tables |

## Repository structure

```
Banking-Analysis/
├── banking_dashboard1.ipynb   # Cleaning, Income Band feature engineering
├── banking_dashboard2.ipynb   # Correlation analysis & segment profiling
├── Banking.csv                # Source dataset (3,000 clients)
├── Banking Dashboard.pbix     # 4-page Power BI dashboard
├── images/                    # Dashboard assets
└── Output/                    # Dashboard screenshots
```

## How to run it

1. Open `banking_dashboard1.ipynb` then `banking_dashboard2.ipynb` in Jupyter (`pandas`, `numpy`, `matplotlib`).
2. Load `Banking.csv` into MySQL to reproduce the SQL-side aggregation and correlation queries.
3. Open `Banking Dashboard.pbix` in Power BI Desktop and repoint the source to your local CSV.

---

**Author:** Gracy Srivastava — Data Analyst (SQL · Power BI · Python) · B.Tech CSE, 2026
[LinkedIn](https://www.linkedin.com/in/gracy2003) · [GitHub](https://github.com/gracy-2003) · gracysrivastava2003@gmail.com
