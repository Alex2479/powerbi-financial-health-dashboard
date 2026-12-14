# DAX Measures Documentation

This file documents all **19 DAX measures** powering the **Financial Health Dashboard**, organized across Income Statement, Balance Sheet, Cash Flow, and Budget Variance reporting.

**Underlying Data Model Tables:**
* `General_Ledger` — Actual financial transactions (`Amount`)
* `Budget` — Planned budget figures (`Budget_Amount`)
* `Chart_of_Accounts` — Financial statement hierarchy (`Statement_Type`, `Category`, `Subcategory`, `Account_Name`)
* `Date` — Dedicated continuous date table for time-intelligence and cumulative calculations

---

## 1. Income Statement & Profitability (9 Measures)

Measures tracking revenue, direct costs, operating overhead, profitability margins, and year-over-year earnings growth.

```dax
Actual IS =
CALCULATE(
    SUM('General_Ledger'[Amount]),
    'Chart_of_Accounts'[Statement_Type] = "Income Statement"
)

Total Revenue =
CALCULATE(
    SUM('General_Ledger'[Amount]),
    'Chart_of_Accounts'[Category] = "Revenue"
)

Total COGS =
CALCULATE(
    SUM('General_Ledger'[Amount]),
    'Chart_of_Accounts'[Category] = "COGS"
)

Gross Profit =
[Total Revenue] - [Total COGS]

Gross Margin % =
DIVIDE([Gross Profit], [Total Revenue], 0)

Operating Expenses =
CALCULATE(
    SUM('General_Ledger'[Amount]),
    'Chart_of_Accounts'[Category] = "Operating Expense"
)

Net Profit =
[Gross Profit] - [Operating Expenses]

Net Profit Margin % =
DIVIDE([Net Profit], [Total Revenue], 0)

Net Profit YoY % =
VAR PrevYear =
    CALCULATE([Net Profit], SAMEPERIODLASTYEAR('Date'[Date]))
RETURN
    DIVIDE([Net Profit] - PrevYear, ABS(PrevYear), 0)
```

---

## 2. Balance Sheet & Liquidity (5 Measures)

Point-in-time cumulative balances calculated across all dates up to the selected period (`Date <= MAX(Date)`), plus short-term liquidity coverage.

```dax
BS Cumulative =
CALCULATE(
    SUM('General_Ledger'[Amount]),
    FILTER(
        ALL('Date'),
        'Date'[Date] <= MAX('Date'[Date])
    )
)

Total Assets =
CALCULATE(
    [BS Cumulative],
    'Chart_of_Accounts'[Category] = "Assets"
)

Total Liabilities =
CALCULATE(
    [BS Cumulative],
    'Chart_of_Accounts'[Category] = "Liabilities"
)

Total Equity =
CALCULATE(
    [BS Cumulative],
    'Chart_of_Accounts'[Category] = "Equity"
)

Current Ratio =
DIVIDE(
    CALCULATE([BS Cumulative], 'Chart_of_Accounts'[Subcategory] = "Current Assets"),
    CALCULATE([BS Cumulative], 'Chart_of_Accounts'[Subcategory] = "Current Liabilities"),
    0
)
```

---

## 3. Cash Flow (2 Measures)

Period-level cash movement and cumulative ending cash balance reconciling directly with Balance Sheet Cash & Cash Equivalents.

```dax
Net Cash Flow =
CALCULATE(
    SUM('General_Ledger'[Amount]),
    'Chart_of_Accounts'[Statement_Type] = "Cash Flow"
)

Ending Cash =
CALCULATE(
    [Net Cash Flow],
    FILTER(
        ALL('Date'),
        'Date'[Date] <= MAX('Date'[Date])
    )
)
```

---

## 4. Budgeting & Variance Analysis (3 Measures)

Compares actual Income Statement performance against planned budget allocations in both dollar and percentage terms.

```dax
Total Budget =
SUM('Budget'[Budget_Amount])

Budget Variance =
[Actual IS] - [Total Budget]

Budget Variance % =
DIVIDE([Budget Variance], [Total Budget], 0)
```
