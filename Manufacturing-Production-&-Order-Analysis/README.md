# Manufacturing Production & Order Analysis (Power BI)

A four-page Power BI report on production performance, order activity, rejection patterns, machine utilization and regional shipments.

# Business questions

- How do orders and cancellations change month to month?
- Where do rejections come from (fabric type, shift, supplier)?
- How well are machines used, and how much time do they sit idle?
- Which buyers and countries drive order and shipment volume?

# Report pages

| Page | Content |
|---|---|
| Dashboard Overview | KPI cards, four month-over-month KPI comparisons, rejection rate by fabric type, orders by top buyers, monthly production with MoM growth |
| Production Overview | Input vs output by month, reject quantity by shift, input quantity by supplier, order status split |
| Machine Overview | Idle vs running hours by machine type, utilization gauge, shipments by country, buyer and ship mode |
| Regional Performance | Map of shipped quantity by country, orders by country, orders by work-in-progress stage |

# Key KPIs

Total Orders, Cancellation Rate %, Rejection Rate %, Machine Utilization Rate %, Average Lead Time, Month-over-Month Production Growth.

# Data model

Star schema with four fact tables (production, machine utilization, work in progress, timeline) sharing date, fabric, machine, order and geography dimensions. A comparison table supplies the previous-month target for each KPI.

# Decisions this dashboard supports

- High rejection for a fabric type, shift or supplier: tighten quality checks
- High idle hours for a machine type: rebalance workload or plan maintenance
- Orders piling up at one stage: remove that bottleneck to cut lead time

# How to open

Open the `.pbix` file in this folder with Power BI Desktop (Windows).

# Tools

Power BI, Power Query, DAX, Data Modeling

# Author

Jahanur Akter · [GitHub profile](https://github.com/jahanurakter) · [LinkedIn](https://www.linkedin.com/in/jahanur)