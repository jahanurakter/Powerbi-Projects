# AdventureWorks Sales Dashboard (Power BI)

A four-page Power BI report on the AdventureWorks sample dataset covering sales, financial performance, product returns and regional analysis.

# Business questions

- Which products and categories drive revenue and profit?
- How do revenue and profit change year over year?
- Which regions and countries perform best?
- Which products have the highest return rates?

# Report pages

| Page | Content |
|---|---|
| Sales Overview | KPI cards (orders, revenue, cost, profit, units), top 10 products, YTD revenue by category, orders by region, units sold by month |
| Financial Overview | Revenue, cost and profit by year, monthly revenue with YoY growth %, profit margin table, top 3 regions by profit |
| Product Details | Return rate by product and category, average order value by month and year, cost vs revenue for top products |
| Region Analysis | Map of profit and revenue by country, orders by country, YoY revenue growth by region |

# Key measures

Total Sales Orders, Total Unit Sold, Total Revenue, Total Cost, Total Profit, Profit Margin %, Average Order Value, Total Returned, Return Rate %, YTD Revenue, YoY Revenue Growth %.

# Data model

Star schema: sales and returns fact tables linked to product, territory, customer and calendar dimensions, with dedicated measure tables.

# Decisions this dashboard supports

- High revenue but high return rate: review product quality before scaling sales
- Strong revenue but low margin in a region: review discounts and costs
- Slowing YoY growth in a category: adjust promotions and inventory

# How to open

Open the `.pbix` file in this folder with Power BI Desktop (Windows).

# Dataset

Microsoft AdventureWorks sample data (practice project).

# Tools

Power BI, DAX, Data Modeling, Time Intelligence

# Author

Jahanur Akter · [GitHub profile](https://github.com/jahanurakter) · [LinkedIn](https://www.linkedin.com/in/jahanur)