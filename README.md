# 📊 E-Commerce Executive Sales & Cohort Retention Dashboard

🔗 **[View Interactive Live Dashboard on Tableau Public](https://public.tableau.com/app/profile/bliss.bliss/viz/E-CommerceExecutiveSalesCohortDashboard/Dashboard1?publish=yes)**

![Dashboard Preview](e-commerce_dashboard.png)

## 🎯 Business Objective
Designed an interactive executive Business Intelligence dashboard to evaluate 4 years of e-commerce transaction data ($2.26M revenue across 4,922 orders), uncover seasonal revenue patterns, and measure long-term customer retention via cohort analysis.

## 🔍 Key Analytical Findings
1. **Executive KPIs:** Overall Average Order Value (AOV) sits at **$459** across **4,922 unique orders**, generating **$2.26M** in total sales.
2. **Category Drivers:** Technology (**Phones**) and Furniture (**Chairs**) represent the highest-performing sub-categories, while Office Supplies (Fasteners/Labels) drive minimal revenue.
3. **Seasonality & Cumulative Growth:** Dual-axis time-series tracking reveals sharp seasonal revenue peaks every **November** (approaching $120k/month), driving steady cumulative growth.
4. **Cohort Retention (`{ FIXED }` LOD Discovery):** By isolating each buyer's first acquisition year using Tableau LOD expressions, cohort tracking proved that **over 70% of 2018 revenue came from loyal 2015 customers returning to purchase**, while net-new customer acquisition slowed significantly.

## 🛠️ Technical Stack & Visual Intelligence Applied
- **Calculated Fields & Aggregate Ratios:** Prevented row-level aggregation errors using `SUM([Sales]) / [Total Orders]` and `COUNTD([Order ID])`.
- **Level of Detail (LOD) Expressions:** `{ FIXED [Customer ID] : MIN([Order Date]) }` to lock acquisition cohorts independent of dashboard filters.
- **Dual-Axis & Table Calculations:** Combined monthly sales volume (bars) with cumulative running total revenue (line).
- **Executive Layout & Interactivity:** Structured using F-pattern visual hierarchy with live cross-filtering across all charts.
