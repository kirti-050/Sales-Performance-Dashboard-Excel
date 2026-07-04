# 📊 Sales Performance Dashboard — Excel Portfolio Project

An end-to-end interactive sales analysis dashboard built in Microsoft Excel, analyzing **9,994 orders** from the Superstore dataset (2014–2017) across 4 regions, 3 product categories, and 17 sub-categories.

---

## 🖥️ Dashboard Preview

> ![Dashboard Preview](Dashboard.png)

---

## 📌 Project Overview

This project simulates a real-world business analyst task — transforming raw transactional sales data into an interactive executive dashboard that enables data-driven decision making. The dashboard allows stakeholders to filter by Region, Category, and Year using interactive slicers, with all charts and KPIs updating dynamically.

**Key Business Finding:** The Tables sub-category is actively losing money despite strong sales volume, and an average discount rate of 16.1% is significantly eroding overall profit margins across all regions.

---

## 🎯 Business Questions Answered

- Which regions and product categories are driving the most revenue and profit?
- Is the business growing profitably over time, or just growing in volume?
- Which sub-categories are loss-making and need immediate pricing review?
- How is discounting behaviour impacting overall profit margins?
- Which region is underperforming relative to its order volume?

---

## 📁 Project Structure

```
Sales-Performance-Dashboard/
│
├── Sales_Performance_Dashboard_Kirti.xlsx   ← Main Excel file
├── Sample - Superstore (Data)               ← Dataset
└── README.md                                ← You are here
```

### Workbook Sheet Structure

| Sheet | Purpose |
|---|---|
| **Dashboard** | Interactive KPI cards, charts, and slicers — main view |
| **Raw Data** | Source data (9,994 rows) with helper columns |
| **Calculations** | SUMIFS/VLOOKUP aggregation tables powering the dashboard |
| **Pivot Analysis** | Pivot Tables and Pivot Charts linked to dashboard |
| **Insights** | Written business insights and strategic recommendations |

---

## 🔧 Excel Features & Functions Used

### Formulas & Functions
| Function | Purpose |
|---|---|
| `SUMIFS` | Multi-condition sales and profit aggregation by region, category, month |
| `COUNTIFS` | Order count by region and category |
| `AVERAGEIFS` | Average discount calculation by region |
| `VLOOKUP` + `IFERROR` | Dynamic category lookup for interactive lookup panel |
| `TEXT` | Extracting Month-Year labels from Order Date for time series |
| `YEAR`, `MONTH` | Date component extraction for sorting and filtering |
| `TRIM` | Cleaning hidden spaces from imported CSV data |
| `DATEVALUE` | Converting text dates to sortable serial numbers |
| `IFS` / Nested `IF` | Performance categorization (High / Medium / Low) |

### Excel Features
- **Pivot Tables** — Region × Category cross-tabulation, monthly trend, sub-category ranking
- **Pivot Charts** — Clustered bar charts and line chart linked to Pivot Tables
- **Slicers** — Region, Category, Year filters connected to all 3 Pivot Tables simultaneously via Report Connections
- **Conditional Formatting** — KPI card color alerting (Profit Margin turns orange below 15% threshold)
- **Data Validation** — Dropdown list controlling dynamic VLOOKUP lookup panel
- **Named Tables** — Structured referencing (`SalesData[Sales]`) for robust, auto-expanding formulas
- **Text to Columns** — Standardizing inconsistent date formats from CSV import
- **Custom Number Formatting** — Currency, percentage, and zero-display formatting

---

## 📊 Key Metrics (2014–2017)

| KPI | Value |
|---|---|
| Total Sales | $22,97,201 |
| Total Profit | $2,86,397 |
| Profit Margin % | 12.5% ⚠️ |
| Total Orders | 9,994 |
| Avg Discount | 16.1% |

> ⚠️ Profit Margin below 15% benchmark — flagged via conditional formatting on dashboard

---

## 💡 Key Business Insights

**1. Growth without profitability**
Sales grew consistently from 2014 to 2017, but the 12.5% profit margin below the 15% benchmark suggests growth is partly driven by heavy discounting rather than organic demand.

**2. Technology drives profit, Furniture destroys it**
Technology delivers the highest profit margins despite not being the top category by sales volume. Furniture shows disproportionately low margins relative to its sales contribution.

**3. Tables sub-category is actively losing money**
Tables recorded negative total profit across the entire analysis period — the single most loss-making product line in the portfolio.

**4. West leads, Central lags**
The West region leads in both sales and profit. The Central region shows the weakest performance despite comparable order counts, suggesting lower average order values or higher discount rates.

**5. Discounting is the primary margin killer**
At 16.1% average discount, orders with discounts above 20% frequently result in negative profit — a structured discount approval policy could significantly improve overall profitability.

---

## 🚀 Strategic Recommendations

1. **Cap discount rates** — especially for Furniture and Tables where discounting pushes margins below zero
2. **Invest in Technology** — highest margins and consistent demand make it the most profitable growth lever
3. **Investigate Central region** — deeper analysis of sales rep performance and customer mix recommended
4. **Set a 15% margin target** — use the dashboard Profit Margin KPI card to monitor monthly progress

---

## 📂 Dataset

**Source:** Superstore Sales Dataset
**Platform:** Kaggle — [Sample Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
**Records:** 9,994 transactions
**Period:** January 2014 — December 2017
**Fields:** Order ID, Order Date, Ship Date, Region, Category, Sub-Category, Sales, Quantity, Discount, Profit

---

## 🛠️ Data Challenges Solved

- **Inconsistent date formats** from CSV import — fixed using Text to Columns (MDY format)
- **Hidden spaces in Month-Year** text causing duplicate values — resolved using TRIM before Remove Duplicates
- **Chronological sorting of text-based month labels** — solved using a Year×100+Month numeric sort key
- **Formula errors on helper columns** — resolved by fixing upstream date parsing in Order Date column

> These real-world data cleaning steps are documented here intentionally — handling messy data is a core analyst skill.

---

## 👩‍💻 About

**Kirti** — BCA Graduate (Data Science & AI), Babu Banarasi Das University, Lucknow

Actively building a data analytics portfolio targeting Data Analyst and Business Analyst roles.

📧 *[kirtisri.vin19@gmail.com]*
🔗 *[www.linkedin.com/in/kirti-srivastava-16a7a3290]*

---

## 📄 License

This project is for portfolio and educational purposes. The Superstore dataset is publicly available via Kaggle.
