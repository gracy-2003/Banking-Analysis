# Banking Dashboard — Loan & Deposit Analytics

Client-segmentation and correlation analysis over a **3,000-client banking portfolio**, delivered as a 4-page interactive Power BI dashboard that replaced manual spreadsheet reporting with live, cross-filtered KPIs — and surfaced a concrete deposit cross-sell opportunity.

**Stack:** MySQL · Python (Pandas, NumPy, Matplotlib) · Power BI (DAX, Data Modeling)

---

## Problem

The portfolio's loan and deposit performance was being reported by hand in spreadsheets, one static view at a time. That made three questions hard to answer:

- Which client relationship tiers actually drive loan and deposit balances?
- What distinguishes a high-value client from an average one?
- Where is the bank *under*-penetrated — clients who borrow well but don't deposit?

## What I built

| Stage | What happened |
|---|---|
| **Segmentation** | Split **3,000 clients** across **4 relationship tiers** — Private Bank, Commercial, Retail, Institutional |
| **Feature engineering** | Engineered an **"Income Band"** feature (Low / Medium / High) to make income comparable across tiers |
| **Correlation analysis** | Ran correlation analysis in **MySQL and Python (Pandas)** across income, savings, and loan/deposit variables to isolate what actually separates high-value clients |
| **Visualisation** | Built a **4-page Power BI dashboard** with **15+ KPIs** and cross-filtering, replacing the manual spreadsheet report with a live interactive one |

## Dashboard pages

1. **Home** — portfolio overview: client counts, total loans, total deposits, tier mix
2. **Loan Analysis** — loan balances by tier, income band, and client profile
3. **Deposit Analysis** — deposit balances and deposit-to-loan ratio by segment
4. **Summary** — consolidated KPI view with cross-filters across every dimension

## Key findings

- **Private Bank clients hold the highest total loan *and* deposit balances** of all four relationship tiers — the segment concentrates value on both sides of the balance sheet.
- **456 high-income clients (≈15% of the portfolio) carry a deposit-to-loan ratio about 3 percentage points below the rest of the client base.** They borrow like high-value clients but don't deposit like them.
- That gap is the headline result: a clearly sized, clearly identified group to target with **deposit products** — a cross-sell opportunity that the previous spreadsheet reporting could not see.
- Income band correlates with balances, but **relationship tier is the stronger segmentation lever** for product targeting.

## Repository structure

```
Banking-Analysis/
├── banking_dashboard1.ipynb   # Cleaning, Income Band feature engineering
├── banking_dashboard2.ipynb   # Correlation analysis & segment profiling
├── Banking.csv                # Source dataset (3,000 clients)
├── Banking Dashboard.pbix     # 4-page Power BI dashboard
├── images/                    # Dashboard screenshots
└── Output/                    # Exported analysis results
```

## How to run it

1. Open `banking_dashboard1.ipynb` then `banking_dashboard2.ipynb` in Jupyter (`pandas`, `numpy`, `matplotlib`).
2. Load `Banking.csv` into MySQL to reproduce the SQL-side aggregation and correlation queries.
3. Open `Banking Dashboard.pbix` in Power BI Desktop and repoint the source to your local `Banking.csv`.

---

**Author:** Gracy Srivastava — Data Analyst (SQL · Power BI · Python)
[LinkedIn](https://www.linkedin.com/in/gracy2003) · [GitHub](https://github.com/gracy-2003)
