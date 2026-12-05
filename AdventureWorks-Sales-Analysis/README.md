# AdventureWorks Sales Analysis Dashboard

> Tracking revenue, profit, returns and regional performance for a bicycle retailer.

A 4-page Power BI report built on the **AdventureWorks** sample dataset. It shows how sales, cost, profit and product returns changed from January 2020 to June 2022, and which products and regions drive the results.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Business Questions](#business-questions)
- [Dataset](#dataset)
- [Data Model](#data-model)
- [Dashboard Pages](#dashboard-pages)
- [KPIs and Definitions](#kpis-and-definitions)
- [Key Insights](#key-insights)
- [Recommendations](#recommendations)
- [Dashboard Preview](#dashboard-preview)
- [How to Open the Project](#how-to-open-the-project)
- [Repository Structure](#repository-structure)
- [Tools Used](#tools-used)
- [Author](#author)

---

## Project Overview
AdventureWorks sells bikes, components, clothing and accessories across six countries. This project turns its order, return, product and territory data into an interactive dashboard so that management can see **what sells, what it earns, and what comes back**.

This is a learning project built during my Data Analysis course.

---

## Business Questions
1. Which products and categories drive revenue and profit?
2. How do revenue and profit change year over year?
3. Which regions and countries perform best?
4. Which products and categories have the highest return rate?
5. Is the profit margin stable over time?

---

## Dataset
**Source:** Microsoft AdventureWorks sample data (course-provided).
**Period:** 1 Jan 2020 – 30 Jun 2022.

| File | Description |
|---|---|
| `Sales Data 2020.csv`, `2021.csv`, `2022.csv` | Order lines: order date, order number, product, customer, territory, quantity (56,046 lines in total) |
| `Returns Data.csv` | Returned quantity by date, territory and product (1,809 rows) |
| `Product Lookup.csv` | Product master data |
| `Product Subcategories Lookup.csv`, `Categories Lookup.csv` | Product hierarchy (4 categories, 37 subcategories) |
| `Territory Lookup.csv` | 10 sales territories with region, country and continent |
| `Customer Lookup.csv` | Customer details (18,148 customers) |
| `Calendar Lookup.csv` | Date table |

**Note:** 2022 contains only January to June, so 2022 is a half year. Compare it with the same months of earlier years, not with full years.

---

## Data Model
Star schema. Sales and returns are the fact tables. They connect to the product, territory and calendar dimensions. Product connects up to subcategory and category. Separate measure tables hold the KPIs and the year-to-date and year-over-year comparison measures.

See `Visualization(Screenshots)/model.png`.

---

## Dashboard Pages

### 1. Sales Overview
KPI cards (orders, revenue, cost, profit, units sold), Top 10 products by sales orders, YTD revenue by category (donut), sales orders by region, units sold by month, and a monthly units-sold KPI comparison.

### 2. Financial Overview
Revenue, cost and profit by year, monthly revenue with YoY growth %, a monthly financial table with profit margin %, and the top 3 regions by profit.

### 3. Product Details
Return rate by category, Top 10 products by return rate, Top 10 products by revenue (cost vs revenue), and average order value (AOV) by month and year.

### 4. Region Analysis
Map of revenue, profit and units sold by country, sales orders by country by year, and YoY revenue growth by region.

**Navigation:** icon buttons in the filter panel on the right.
**Slicers:** Year (2020, 2021, 2022) and Month.

---

## KPIs and Definitions

| KPI | Definition |
|---|---|
| Total Sales Orders | Number of distinct order numbers |
| Total Unit Sold | Sum of order quantity |
| Total Revenue | Units sold × product price |
| Total Cost | Units sold × product cost |
| Total Profit | Revenue − Cost |
| Profit Margin % | Profit ÷ Revenue |
| Average Order Value (AOV) | Revenue per order |
| Total Returned | Sum of returned quantity |
| Return Rate % | Returned quantity ÷ units sold |
| YTD Revenue | Revenue from 1 January up to the selected date |
| YoY Revenue Growth % | Change in revenue against the same period last year |

---

## Key Insights

| Metric | Result |
|---|---|
| Total sales orders | **25,164** |
| Units sold | **84,174** |
| Total revenue | **$24.91M** |
| Total cost | **$14.46M** |
| Total profit | **$10.46M** |
| Profit margin | **41.97%**, stable between about 41.4% and 42.5% every month |
| Returns | **1,828 units returned**, a return rate of about **2.2%** |
| Orders by year | 2020: 2,630 · 2021: 10,695 · 2022 (Jan–Jun): 11,839 |
| Top regions by orders | Australia (6,060), Southwest (4,992), Northwest (3,675) |
| Top 3 regions by profit | Australia, Southwest, Northwest |
| Highest return rate by category | Bikes, then Clothing, then Accessories |

**Story:** the business grew strongly after 2020. The profit margin is steady, which means growth came from volume and not from discounting. Returns are low overall, but bikes return the most, and the same few models (the Road-650 and Mountain-100 ranges) appear at the top of the return list.

---

## Recommendations
1. Review quality and fit for the products with the highest return rates before pushing more sales.
2. Protect the stable 42% margin while volume grows. Watch discounts in the fastest-growing regions.
3. Focus marketing and stock on Australia and the US-based regions, which lead orders and profit.
4. Check why revenue dips in the second half of the year, and adjust promotions and inventory.

---

## Dashboard Preview

### Data Model
![Data Model](Visualization%28Screenshots%29/model.png)

### Sales Overview
![Sales Overview](Visualization%28Screenshots%29/03.sales-overview.png)

### Financial Overview
![Financial Overview](Visualization%28Screenshots%29/01.financial-overview.png)

### Product Details
![Product Details](Visualization%28Screenshots%29/02.product-details.png)

### Region Analysis
![Region Analysis](Visualization%28Screenshots%29/04.region-analysis.png)

---

## How to Open the Project
1. Install **Power BI Desktop** (free, Windows).
2. Download or clone this repository.
3. Open `Pbix File/AdventureWorks_Sales_Analysis.pbix`.
4. If Power BI shows a data-source error, go to **Home → Transform data → Data source settings**, point each source to the files in the `CSV Files` folder, then click **Refresh**.

---

## Repository Structure
```
AdventureWorks-Sales-Analysis/
├── CSV Files/
│   ├── Calendar Lookup.csv
│   ├── Categories Lookup.csv
│   ├── Customer Lookup.csv
│   ├── Product Lookup.csv
│   ├── Product Subcategories Lookup.csv
│   ├── Returns Data.csv
│   ├── Sales Data 2020.csv
│   ├── Sales Data 2021.csv
│   ├── Sales Data 2022.csv
│   └── Territory Lookup.csv
├── Pbix File/
│   └── AdventureWorks_Sales_Analysis.pbix
├── Visualization(Screenshots)/
│   ├── 01.financial-overview.png
│   ├── 02.product-details.png
│   ├── 03.sales-overview.png
│   ├── 04.region-analysis.png
│   └── model.png
└── README.md
```

---

## Tools Used
- **Power BI Desktop**: data modelling and visuals
- **DAX**: measures, time intelligence (YTD, YoY)
- **CSV**: course-provided data

---

## Author
**Jahanur Akter**
Course: Data Analysis
Contact: `jahanurakter02@gmail.com` | LinkedIn: `https://www.linkedin.com/in/jahanur/`
