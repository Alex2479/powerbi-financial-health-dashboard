# Financial Health Dashboard (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-19%20Measures-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-2ea44f?style=for-the-badge)

An interactive 4-page **Financial Health Dashboard** designed for Small and Medium Enterprises (SMEs) to monitor core financial statements, track profitability and budget variance, and forecast future performance over a 3-year historical period (2024–2026) with 12-month projections into 2027.

---

## Key Financial Insights (2024–2026)

* **Strong Top-Line Growth:** Total Revenue grew from **$1.42M** (2024) to **$2.05M** (2026), reaching **$5.16M** across the three-year period.
* **Expanding Profitability:** Cumulative Gross Profit reached **$3.34M** (**64.66%** Gross Margin), while quarterly Net Profit Margin improved steadily from **14.15%** (Q1 2024) to **26.82%** (Q4 2026).
* **Tight Budget Execution:** Actual performance tracked closely against the **$9.19M** 3-year total budget with an overall variance of **$10K (0.11%)**.
* **Reconciled Balance Sheet & Liquidity:** By year-end 2026, Total Assets reached **$1,429,926** (Equity: **$1,317,505**; Liabilities: **$112,421**), with Cash & Cash Equivalents (**$1,044,221**) reconciling exactly with cumulative 3-year Net Cash Flow.
* **2027 Outlook:** Exponential smoothing forecasts project continued upward trajectories across Revenue, Net Profit, and Net Cash Flow, capturing consistent Q4 revenue peaks and Q1 seasonal dips.

---

## Dashboard Pages & Previews

### 1. Executive Overview
High-level KPI cards (`Total Revenue`, `Net Profit`, `Net Profit Margin %`, `Ending Cash`, `Current Ratio`) and multi-year trend visuals for rapid executive decision-making.

![Executive Overview](assets/01-executive-overview.png)

### 2. Financial Statements
Fully reconciled **Income Statement**, **Balance Sheet**, and **Cash Flow Statement** matrices with category drill-downs and synced year filtering.

![Financial Statements](assets/02-financial-statements.png)

### 3. Budget & Profitability
Account-level **Budget vs. Actual** variance tracking alongside a dual-axis quarterly **Profitability & Margin Trend** chart (`Total Revenue`, `Total COGS`, `Gross Profit`, `Gross Margin %`, and `Net Profit Margin %`).

![Budget and Profitability](assets/03-budget-profitability.png)

### 4. Financial Forecasting
12-month forward projections into 2027 for **Revenue**, **Net Profit**, and **Net Cash Flow** using Power BI's native time-series forecasting with 95% confidence intervals.

![Financial Forecasting](assets/04-financial-forecasting.png)

---

## Data Model & Technical Architecture

* **Tables:** Star-schema structure built from `General_Ledger` and `Budget` (fact tables), `Chart_of_Accounts` (dimension table), and a dedicated `Date` table.
* **DAX Measures Table:** Centralized calculation layer covering 19 custom measures:
  * *Income Statement & Profitability:* `Actual IS`, `Total Revenue`, `Total COGS`, `Gross Profit`, `Gross Margin %`, `Operating Expenses`, `Net Profit`, `Net Profit Margin %`, `Net Profit YoY %`
  * *Balance Sheet & Cash Flow:* `BS Cumulative`, `Total Assets`, `Total Liabilities`, `Total Equity`, `Current Ratio`, `Net Cash Flow`, `Ending Cash`
  * *Budgeting:* `Total Budget`, `Budget Variance`, `Budget Variance %`
* **Interactive Features:** Cross-page synced `Year` slicers, hierarchical matrix drill-downs, dynamic tooltips, and native Analytics Pane forecasting.
* **Full DAX Documentation:** View all 19 measures and formulas in [DAX_Measures.md](DAX_Measures.md).

---

## Repository Structure

```text
├── assets/             # High-resolution screenshots of all 4 dashboard pages
├── dashboard/          # Power BI Desktop file (.pbix) and static report export (.pdf)
├── data/               # Source Excel dataset
├── DAX_Measures.md     # Complete documentation of all 19 DAX measures
└── README.md           # Project documentation and financial insights
```

---

