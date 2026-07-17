# AdventureWorks Sales Analysis Dashboard

A Power BI business intelligence solution that consolidates sales, product, customer, and returns data from AdventureWorks into an interactive four-page dashboard, enabling leadership to monitor performance, evaluate product profitability, understand customer behavior, and prioritize retention actions through RFM segmentation.

![Executive Overview](screenshots/01_executive_overview.png)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Dataset Description](#dataset-description)
- [Data Modeling](#data-modeling)
- [Dashboard Overview](#dashboard-overview)
  - [Executive Overview Page](#1-executive-overview-page)
  - [Product Analysis Page](#2-product-analysis-page)
  - [Customer Analysis Page](#3-customer-analysis-page)
  - [RFM Customer Segmentation Page](#4-rfm-customer-segmentation-page)
- [DAX Highlights](#dax-highlights)
- [Business Insights](#business-insights)
- [Technical Skills Demonstrated](#technical-skills-demonstrated)
- [Repository Structure](#repository-structure)
- [Future Improvements](#future-improvements)
- [How to Use](#how-to-use)
- [Conclusion](#conclusion)

---

## Project Overview

This project transforms the AdventureWorks transactional dataset into a decision-support dashboard for a bicycle and cycling-accessories retailer. It covers sales performance, product profitability, customer behavior, and customer segmentation in a single connected data model, replacing static reporting with an interactive, filterable analytics experience built in Power BI.

The dashboard is organized into four functional pages — **Overview**, **Product**, **Customer**, and **RFM** — each targeting a distinct business audience, from executive leadership to product and CRM teams.

## Business Problem

A retail business selling bikes, accessories, and clothing across multiple territories needs a consolidated view of revenue performance, product-level profitability, and customer value in order to:

- Track whether revenue is trending toward or away from target.
- Identify which product categories and territories drive the majority of revenue and returns.
- Understand which customer segments generate the most value and which are at risk of churning.

Without a unified model connecting sales, returns, product, and customer data, these questions require manual, disconnected analysis across multiple data sources.

## Project Objectives

- Build a single source of truth by integrating sales, returns, product, customer, and territory data into a star schema data model.
- Design KPI cards and trend visuals that allow month-over-month (MoM) performance tracking against a defined revenue target.
- Break down revenue and profitability by product category, subcategory, and individual SKU.
- Profile the customer base by demographics (gender, occupation, education) and by revenue contribution.
- Apply RFM (Recency, Frequency, Monetary) segmentation to classify customers into actionable groups and quantify each group's contribution to revenue.
- Implement reusable DAX measures for time intelligence, KPI calculation, and contribution analysis to support dynamic, filter-aware reporting.

## Dataset Description

The dashboard is built on the AdventureWorks dataset, structured into fact and dimension tables:

| Table | Type | Grain | Purpose |
|---|---|---|---|
| Sales Data | Fact | One row per order line item | Core transactional sales data (order number, quantity, customer, product, date) |
| Fact_Returns Data | Fact | One row per returned quantity of a product, in a territory, on a date | Supports return rate and product quality analysis |
| Dim_Customer | Dimension | One row per customer | Customer demographics for segmentation and behavioral analysis |
| Dim_Product | Dimension | One row per product | Product attributes (cost, price, color, size, SKU) for sales and profitability analysis |
| Dim_Product_Categories | Dimension | One row per product category | Highest-level product classification |
| Dim_Product_Subcategories | Dimension | One row per product subcategory | Mid-level classification, linked to category |
| Dim_Territory | Dimension | One row per sales territory (city) | Geographical attributes for regional analysis |
| Dim_Date | Dimension | One row per calendar date | Supports all time intelligence calculations |
| RFM Table | Analytical | One row per customer | Stores Recency, Frequency, Monetary scores and derived RFM segment per customer |

Key relationships:

- `Dim_Product_Categories[ProductCategoryKey]` → `Dim_Product_Subcategories[ProductCategoryKey]`
- `Dim_Product_Subcategories[ProductSubcategoryKey]` → `Dim_Product[ProductSubcategoryKey]`
- `Dim_Product[ProductKey]` → `Sales Data[ProductKey]` and `Fact_Returns Data[ProductKey]`
- `Dim_Customer[CustomerKey]` → `Sales Data[CustomerKey]`
- `Dim_Territory[SalesTerritoryKey]` → `Dim_Customer[SalesTerritoryKey]` and `Fact_Returns Data[TerritoryKey]`
- `Dim_Date[Date]` → `Sales Data[OrderDate]` and `Fact_Returns Data[ReturnDate]`

## Data Modeling

The model follows a **star schema**, with two fact tables (`Sales Data` and `Fact_Returns Data`) surrounded by conformed dimension tables (`Dim_Product`, `Dim_Customer`, `Dim_Territory`, `Dim_Date`) and a supporting analytical table (`RFM Table`).

**Why a star schema:**

- Simplifies relationships into single-direction, one-to-many paths between dimensions and facts, which keeps DAX filter propagation predictable and measures easier to maintain.
- Improves query performance in the VertiPaq engine by minimizing the number of joins the engine must resolve at query time compared to a normalized (snowflake or OLTP-style) structure.
- Makes the model self-explanatory for business users building their own visuals, since every fact table can be sliced by any connected dimension without ambiguity.

**Category and Subcategory separation:** Product categories and subcategories are kept in two separate dimension tables rather than flattened into `Dim_Product`. This normalizes the product hierarchy, avoids repeating category text on every product row, allows the hierarchy to be reused independently of the product grain, and lets filters flow cleanly from `Dim_Product_Categories` through `Dim_Product_Subcategories` down to `Dim_Product` and the fact tables.

**Role of Dim_Date:** A dedicated date dimension is used instead of relying on the date columns embedded in the fact tables. This is required to support Time Intelligence functions such as `DATEADD`, enables consistent Month/Year hierarchies across both `Sales Data[OrderDate]` and `Fact_Returns Data[ReturnDate]`, and ensures that MoM comparisons are calculated against a continuous calendar rather than gaps created by dates with no transactions.

**Filter direction:** Relationships are set to single-direction filtering from dimensions to fact tables, following the standard star schema pattern, so that slicers on `Dim_Product`, `Dim_Customer`, `Dim_Territory`, and `Dim_Date` filter both `Sales Data` and `Fact_Returns Data` simultaneously, keeping revenue and return-rate visuals in sync.

![Data Model](screenshots/05_data_model.png)

## Dashboard Overview

### 1. Executive Overview Page

![Executive Overview Page](screenshots/01_executive_overview.png)

**Business purpose:** Gives leadership a single-screen snapshot of overall business health and trend direction, filterable by Year, Month-Year, Subcategory, and Product.

**KPIs:**
- Total Revenue, Total Profit, Total Orders, Return Rate, Average Order Value — each shown with MoM percentage-point or percentage change.

**Visuals:**
- **Revenue and Target Revenue Trend** — a combo bar-and-line chart plotting actual revenue against a revenue target across the full time series (Jan 2023–2025), allowing leadership to see whether the business is ahead of or behind target month by month.
- **Revenue by Territory** — a horizontal bar chart ranking cities by revenue, showing that a small number of territories account for the vast majority of revenue.
- **Revenue Contribution by Category** — a bar chart showing revenue share across Bikes, Accessories, and Clothing.
- **Return Rate by Category** — a donut chart comparing return rate across the same three categories.
- **Top 10 Product by Revenue** — a ranked table combining revenue, orders, quantity sold, and return rate for the top-selling SKUs.

**Business questions answered:**
- Is revenue tracking ahead of or behind target this period?
- Which territories and product categories are the primary revenue drivers?
- Are returns concentrated in specific categories or specific products?

**Decisions this page supports:** Reallocating sales or marketing investment toward underperforming territories, setting realistic revenue targets for upcoming periods, and flagging categories or SKUs with disproportionately high return rates for quality review.

### 2. Product Analysis Page

![Product Analysis Page](screenshots/02_product_analysis.png)

**Business purpose:** Provides a product-level lens on revenue and profitability so category and merchandising teams can evaluate which subcategories and SKUs are performing best.

**KPIs:**
- Total Revenue, Total Profit, Quantity Sold, % Profit Margin — each with MoM comparison.

**Visuals:**
- **Revenue by Subcategory** — a horizontal bar chart ranking subcategories (Road Bikes, Mountain Bikes, Touring Bikes, Tires and Tubes, Helmets, Jerseys, and others) by revenue.
- **Top 10 Product by Revenue** — a bar chart of the highest-revenue individual products.
- **Revenue vs Profit by Subcategory** — a scatter plot positioning Bikes, Accessories, and Clothing by revenue (x-axis) against total profit (y-axis), making it possible to see which category delivers the strongest revenue-to-profit relationship.
- **Product Performance Detail** — a granular table listing each top product's revenue, profit, orders, quantity sold, profit margin percentage, and return rate.

**Business questions answered:**
- Which subcategories generate the most revenue, and does that align with profit contribution?
- Which individual SKUs are top performers, and which carry margin or return-rate concerns?
- How does the Bikes category compare to Accessories and Clothing on the revenue-to-profit relationship?

**Decisions this page supports:** Prioritizing inventory and marketing spend toward high-margin, high-revenue subcategories; reviewing pricing or sourcing for products with high revenue but comparatively low margin; and identifying SKUs where a high return rate may be eroding profitability despite strong sales volume.

### 3. Customer Analysis Page

![Customer Analysis Page](screenshots/03_customer_analysis.png)

**Business purpose:** Profiles the customer base to help CRM and marketing teams understand who is buying, how often, and what demographic segments contribute most value.

**KPIs:**
- Total Customers, Average Revenue per Customer, Average Orders per Customer, Return Rate — each with MoM comparison.

**Visuals:**
- **Top 10 Customer by Revenue** — a ranked bar chart identifying the highest-value individual customers.
- **Total Revenue by Gender** — a donut chart splitting revenue between Female, Male, and Unknown customers, showing a near-even split between the two known genders.
- **Revenue by Occupation** — a bar chart ranking revenue across occupation categories (Professional, Skilled Manual, Management, Clerical, Manual), with Professional customers contributing the most.
- **Revenue by Education** — a stacked bar chart breaking down revenue by education level and home-ownership status.

**Business questions answered:**
- Which individual customers represent the most concentrated revenue risk or opportunity?
- Are there meaningful demographic patterns (gender, occupation, education) in purchasing behavior?
- Is average revenue and order frequency per customer improving or declining month over month?

**Decisions this page supports:** Designing targeted campaigns around the occupation and education segments that already over-index on revenue, prioritizing account management attention on top individual customers, and monitoring whether customer-level KPIs (average revenue, average orders) are trending favorably.

### 4. RFM Customer Segmentation Page

![RFM Customer Segmentation Page](screenshots/04_rfm_customers.png)

**Business purpose:** Translates raw purchase history into actionable customer segments using Recency, Frequency, and Monetary (RFM) scoring, giving CRM teams a prioritized view of who to retain, re-engage, or reward.

**KPIs (customer counts by segment):**
- Champion: 2,344
- Loyal: 2,670
- Potential: 1,804
- New: 368
- At Risk: 3,432
- Hibernating: 6,798

**Visuals:**
- **Customer Distribution** — a donut chart showing the proportion of the customer base in each RFM segment, with Hibernating and At Risk together representing the largest share of the customer count.
- **Revenue Contribution by Segment** — a bar chart showing that Champions and At Risk customers contribute the largest shares of revenue among all segments, followed by Loyal Customers.
- **Frequency vs Monetary by RFM Segment** — a scatter plot plotting each customer by purchase frequency against monetary value, color-coded by segment, visually separating high-value Champions from low-engagement Hibernating customers.
- **Segment Performance Detail** — a table combining customer count, revenue, profit, average orders per customer, and return rate for each RFM segment.

**Business questions answered:**
- Which customers are highly engaged and valuable (Champions) versus disengaged (Hibernating)?
- How much revenue is concentrated in the At Risk segment, which represents customers who were previously active but have not purchased recently?
- Does customer engagement (frequency, recency) correlate with revenue contribution?

**Decisions this page supports:** Launching retention campaigns targeted at the At Risk segment before revenue is lost, designing loyalty or upsell programs for Champions and Loyal Customers, and evaluating whether the large Hibernating segment justifies a reactivation campaign or should be deprioritized.

## DAX Highlights

Rather than listing every measure individually, the DAX layer is organized into functional groups that mirror how the business asks questions of the data:

**Time Intelligence**
Measures such as `Previous Month Revenue`, `Previous Month Order`, `Previous Month Profix`, and `Previos Month Return Rate` use `DATEADD(Dim_Date[Date], -1, MONTH)` to shift the current filter context back one month. This pattern underpins every MoM comparison on the dashboard and depends entirely on the dedicated `Dim_Date` table to produce a continuous, gap-free calendar for period-over-period calculations.

**KPI Calculation**
Core business measures — `Total Revenue`, `Total Cost`, `Total Profix`, `% Profix Margin`, `Avg Order Value`, `Total Orders`, `Quantity Sold`, and `Return Rate` — form the foundation KPIs surfaced as cards across all four pages. `Total Revenue` uses `SUMX` over the sales table with `RELATED(Dim_Product[ProductPrice])`, ensuring revenue is always recalculated from quantity and unit price at the correct grain rather than stored as a static column.

**Customer Analytics**
Measures such as `Total Customers` (`DISTINCTCOUNT` on `CustomerKey`), `Avg Revenue/Customer`, and `Avg Orders/Customer` translate transactional data into customer-level KPIs, enabling the Customer Analysis page to report on customer value independently of raw order volume.

**Product Analytics**
`Quantity Sold`, `Quantity Return`, `Category Contribution %`, and the underlying revenue-by-subcategory logic support product-level profitability analysis, letting the Product Analysis page rank subcategories and SKUs consistently regardless of which slicers are applied.

**RFM**
Segment-specific measures — `Champion Customer`, `Loyal Customers`, `At Risk Customers`, `Hibernating Customers`, `New Customers`, and `Potential Loyalists Customers` — each use `CALCULATE` with a fixed filter on `RFM Table[RFM_Segment]` to count customers within a specific segment regardless of external filter context, which is what allows the RFM page's KPI cards to always reflect true segment totals.

**Contribution Analysis**
`Category Contribution %` and `Customer Segment Contribution %` use `REMOVEFILTERS` (applied to `Dim_Product_Categories[CategoryName]` and `RFM Table[RFM_Segment]` respectively) inside a `CALCULATE` to compute an unfiltered denominator, then divide the filtered revenue by that total. This pattern is what makes it possible to show "this category is X% of total revenue" or "this segment is X% of total revenue" correctly, even as the user applies other slicers on the page.

These groupings matter because they reflect a **reusable, filter-context-aware measure design**: rather than hardcoding one-off calculations per visual, each measure is built to remain correct as users interact with slicers, which is the core discipline that separates a maintainable DAX layer from a collection of static numbers.

## Business Insights

Based only on what the dashboard displays:

- Revenue is concentrated in a small number of territories, with Can Tho, Da Nang, and Hanoi contributing the majority of total revenue while several smaller territories contribute a negligible share.
- The Bikes category drives the large majority of total revenue (94.3%), while Accessories and Clothing together represent a small fraction of sales, indicating that overall business performance is closely tied to bike sales specifically.
- Return rate is highest in the Bikes category relative to Accessories and Clothing, which, combined with Bikes' outsized revenue share, means return-related costs are also concentrated in that category.
- Revenue is nearly evenly split between male and female customers, suggesting the customer base is not skewed toward a single gender segment.
- Professional and Skilled Manual occupation segments contribute more revenue than Management, Clerical, or Manual segments, indicating that occupation-based targeting could be a relevant lever for marketing.
- The Hibernating and At Risk RFM segments together represent the largest share of the customer base by count, while Champions and At Risk customers contribute the largest shares of revenue — this dashboard enables stakeholders to identify which currently active high-value customers are showing early signs of disengagement before they fully churn.
- Champions, despite being a smaller group by customer count than Hibernating or At Risk, contribute a disproportionately large share of total revenue, consistent with a typical Pareto-style concentration of value among the most engaged customers.

## Technical Skills Demonstrated

- **Data Modeling** — Designed a star schema with two fact tables, six dimension tables, and a derived RFM analytical table, including deliberate normalization of the product category hierarchy.
- **Power Query** — Shaped and prepared source tables (customer, product, territory, sales, and returns data) prior to loading into the model.
- **DAX** — Authored 30+ measures spanning time intelligence, KPI calculation, customer and product analytics, RFM segmentation, and contribution analysis using `CALCULATE`, `DATEADD`, `REMOVEFILTERS`, `SUMX`, `DIVIDE`, and `SWITCH`.
- **Time Intelligence** — Implemented consistent month-over-month comparisons across every KPI card using a dedicated date dimension.
- **Customer Segmentation (RFM)** — Modeled and visualized a six-segment RFM framework (Champions, Loyal, Potential, New, At Risk, Hibernating) with segment-level revenue, profit, and return-rate reporting.
- **Interactive Dashboard Design** — Built a four-page, cross-filtered report with global slicers (Year, Month Year, Subcategory, Product) and a consistent visual system across all pages.
- **Business Intelligence Best Practices** — Applied single-direction star schema filtering, reusable measure design, and MoM variance indicators (arrows and percentage-point deltas) aligned with executive reporting conventions.

## Repository Structure

```
adventureworks-sales-analysis-dashboard/
│
├── README.md                     # Project documentation (this file)
├── AdventureWorks_Dashboard.pbix # Power BI report file
│
├── data/
│   └── (source tables used to build the model)
│
├── docs/
│   ├── Data_Dictionary.docx      # Table and column definitions
│   └── Measures.docx             # Full DAX measure reference
│
└── screenshots/
    ├── 01_executive_overview.png
    ├── 02_product_analysis.png
    ├── 03_customer_analysis.png
    ├── 04_rfm_customers.png
    └── 05_data_model.png
```

## Future Improvements

- Extend the RFM model with a dynamic scoring engine (e.g., quintile-based scoring) computed directly in DAX rather than as a static precomputed table, so segments update automatically as new transactions are loaded.
- Add a dedicated Returns Analysis page to investigate return reasons and root causes at the product and territory level, beyond the return-rate figures currently embedded in the Overview and Product pages.
- Incorporate forecasting (e.g., a revenue forecast measure) to complement the existing Revenue Target line.
- Add row-level security (RLS) by territory to support a multi-region sales organization where each regional manager should only see their own territory's data.
- Publish the report to Power BI Service with a scheduled refresh against a live or cloud-hosted data source.

## How to Use

1. Clone this repository.
2. Open `AdventureWorks_Dashboard.pbix` in Power BI Desktop (version 2.100 or later recommended).
3. If prompted, update the data source path to point to your local copy of the AdventureWorks dataset.
4. Use the Year, Month Year, Subcategory, and Product slicers at the top of each page to filter the report.
5. Navigate between pages using the left-hand navigation panel (Overview, Product, Customer, RFM).

## Conclusion

This project demonstrates an end-to-end business intelligence workflow: translating a raw transactional dataset into a governed star schema, building a reusable DAX measure library, and packaging the results into an interactive dashboard designed around real business questions rather than raw data exploration. The combination of executive KPI tracking, product profitability analysis, customer profiling, and RFM segmentation reflects the type of analytics deliverable expected from a BI developer or data analyst working directly with commercial stakeholders.
